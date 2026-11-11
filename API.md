# API Reference

The application has multiple API routes. This page details the currently used routes during app usage. The first is the endpoint for the sensor measurements. The others are the endpoints the sidecar requests during all periodical actions.

### Sensor Ingest
As the measurements are sent from the Raspberry Pi base station to the application via a REST API, you could design different sensor hardware compatible with the application.
#### /api/v2/energy
Auth: `Authorization: Bearer <sensor-token>`
**POST**: Send measurements from the base station to the application for storage in the database. The request is built like this:

| Field         | Type                      | Required | Notes                                                                                                                                                                                                            |
| ------------- | ------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| value         | number                    | yes      | DIGITAL: total consumption in kWh, accumulating, must be > 0. Every request must be larger or equal than the previous.<br><br>ANALOG: meter reading, delta computed server-side; <= 0 accepted with 200, ignored |
| value_out     | number                    | no       | DIGITAL: total feed-in in kWh, accumulating                                                                                                                                                                      |
| value_current | number                    | no       | Current power in W                                                                                                                                                                                               |
| date          | ISO date-time or epoch ms | no       | Defaults to now. Always UTC                                                                                                                                                                                      |
| sensor_type   | 0 / 1                     | yes      | 0 = DIGITAL, 1 = ANALOG                                                                                                                                                                                          |

   Responses, Errors: JSON `{ status, statusMessage, success: false }`: 
   - 200 ok 
   - 400 invalid data / value <= 0 (digital) / value too high 
   - 401 token missing/invalid 
   - 404 no user or sensor 
   - 500 DB error

#### Cron Endpoints

#### /api/peaks
   Auth: `Authorization: Bearer <cron-secret>` see deploying the app (link)
   **GET**: Enqueue all sensors for peak processing.
	   For every sensor with an assigned user, computes the last completed half-hour window (in the user's timezone) and pushes `{ sensor, start, end }` into `peaks_queue`.

   **POST**: Process one peak.
	   Runs peak detection for `message.sensor` in `message.start` to `message.end`. The POST body is exactly the element the `GET` put into the queue. it is send unmodified:` { msg_id, read_ct, message: { ... } }`. `msg_id` identifies the queue element and the server action will delete the entry from the queue.

#### /api/anomalies
   Auth: `Authorization: Bearer <cron-secret>` see deploying the app (link)
   **GET**: Enqueue all sensors for anomaly processing.
	   For every user with anomaly reports enabled, computes the same half-hour window and pushes `{ user, sensor, start, end }` into `anomalies_queue`.

   **POST**: Process one anomaly.
	   Runs anomaly detection for the message, similar to **/api/peaks**.
  
#### /api/hints
   Auth: `Authorization: Bearer <cron-secret>` see deploying the app (link)
   **GET**: Enqueue hints for all users.
	   For every active user with a sensor and hints enabled. Skips users that already have a hint today or have too little sensor data. Pushes `{ userId, sensorId, timezone }` into `hints_queue`. Returns `{statusMessage, queued, skipped, total }`. This function is only available in experiment mode see deploying the app (link)

   **POST**: Process the hints.
	   Generates a hint for `message.userId`. Returns `{statusMessage, status, generated }`. The POST body is exactly the element the `GET` put into the queue. it is send unmodified:` { msg_id, read_ct, message: { ... } }`. `msg_id` identifies the queue element and the server action will delete the entry from the queue.

#### /api/reports
   Auth: `Authorization: Bearer <cron-secret>` see deploying the app (link)
   **GET**: Enqueue reports for all users.
	   For every user whose report weekday config includes today and who has sensor data in the last 2 days. Computes the range from the previous configured report day to yesterday and pushes `{ userId, sensorId, start, end }` into `reports_queue`.

   **POST**: Process one report.
	   Loads daily consumption sums, calculates the report with the user's pricing data and stores it. The POST body is exactly the element the `GET` put into the queue. it is send unmodified:` { msg_id, read_ct, message: { ... } }`. `msg_id` identifies the queue element and the server action will delete the entry from the queue. 
	   Skips with "No energy data" / "No pricing data" if prerequisites are missing.

#### /api/spot-prices
   Auth: `Authorization: Bearer <cron-secret>` see deploying the app (link)
   **GET**: Fetch and store SMARD day-ahead prices.
	   Fetches current day + next day from SMARD and upserts into the `spot_price` table (on first run, backfills the last 7 days). Returns `{ statusMessage, inserted, range? }`. It should be run after market closure to receive the day-ahead prices, which is after 10:00 UTC.
