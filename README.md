# Real-time Monitoring System for Rideau Canal Skateway

CST8916 Final Project – Remote Data and Real-time Applications, Fall 2026

This project simulates ice and weather readings at three locations along the Rideau Canal Skateway in Ottawa and uses Azure services to process, store and visualize the readings. All readings are synthetic and are not official skating safety information.

## Student Information

- Name: Jinyu Biao
- Student ID: 041294596
- Course: CST8916 – Fall 2026
- [Repository links](LINKS.md)

## Scenario Overview

The project scenario is to build a monitoring system for the National Capital Commission. Its objectives are to ingest sensor telemetry, calculate five-minute summaries, classify the simulated conditions, archive historical results, and display recent measurements in a web dashboard.

## System Architecture

![System architecture](architecture/architecture-diagram.png)

The local simulator sends JSON telemetry to Azure IoT Hub. Azure Stream Analytics consumes the stream, groups readings by location in five-minute tumbling windows, and writes the same aggregation to Cosmos DB and Blob Storage. An Express backend hosted on Azure App Service reads the latest records and the last hour of history from Cosmos DB. The browser refreshes the dashboard every 30 seconds and displays two Chart.js trend charts. Blob Storage is used for historical archival, not as the dashboard's primary query source.

## Implementation Overview

### Sensor simulation and IoT Hub

The [Python simulator](https://github.com/JinyuBiaoAC/rideau-canal-sensor-simulation) registers connections for `dows-lake`, `fifth-avenue` and `nac` using device-specific connection strings. The three devices are registered in `rideau-iot-jinyu`. Each simulation cycle sends timestamped JSON measurements for ice thickness, surface temperature, snow accumulation and external temperature, then sleeps for 10 seconds. Connection strings are kept in local environment variables.

### Stream Analytics

The job reads JSON from `IoTHubInput`. It uses the sensor event timestamp, groups by location and a five-minute tumbling window, and assigns the window-end timestamp to each aggregate. The [Stream Analytics query](stream-analytics/query.sql) contains the implementation. Verify that the saved query matches the deployed version.

The aggregate includes average, minimum and maximum ice thickness; average, minimum and maximum surface temperature; maximum snow accumulation; average external temperature; and reading count.

| Safety status | Condition (using average values) |
| --- | --- |
| Safe | Ice thickness >= 30 cm and surface temperature <= -2 °C |
| Caution | Ice thickness >= 25 cm and surface temperature <= 0 °C, if not Safe |
| Unsafe | Otherwise |

### Cosmos DB

Azure Cosmos DB for NoSQL stores the aggregated documents. Database: `RideauCanalDB`; container: `SensorAggregations`; partition key: `/location`. Each document has an ID formed from its location and aggregation timestamp. The Stream Analytics output is `CosmosDBOutput`.

### Blob Storage

`BlobOutput` writes historical aggregates to the `historical-data` container, using the path pattern `aggregations/{date}/{time}` and line-separated JSON.

### Web dashboard and App Service

The [dashboard repository](https://github.com/JinyuBiaoAC/rideau-canal-dashboard) contains an Express server and an HTML/CSS/JavaScript frontend. The `GET /api/dashboard` endpoint retrieves the latest record per location and the last hour of history. The UI displays location cards, safety badges, overall status, and ice thickness and surface temperature charts. Data more than ten minutes old is marked Unknown; the system is Degraded when a location has missing, stale or invalid status data. Current Unsafe status has priority in the overall safety summary.

The app was deployed to Linux App Service in Sweden Central, using Node.js 22 LTS and the F1 plan. Cosmos DB credentials are stored in App Service environment variables, not in the frontend or repository. The ZIP deployment uses Azure build automation to install dependencies.

## Repository Links

- [Main documentation](https://github.com/JinyuBiaoAC/rideau-canal-monitoring)
- [Sensor simulation](https://github.com/JinyuBiaoAC/rideau-canal-sensor-simulation)
- [Web dashboard](https://github.com/JinyuBiaoAC/rideau-canal-dashboard)
- [Live dashboard](https://rideau-dashboard-jinyu-b8a3ajcsfdbua3d7.swedencentral-01.azurewebsites.net/)

## Video Demonstration

VIDEO_URL_PENDING – replace with the unlisted YouTube link after recording (maximum 10 minutes).

## Setup Instructions

Prerequisites: Azure subscription, Python, Node.js 22, npm and Git.

1. Create an IoT Hub and register three devices. Configure the simulator's `.env` with their connection strings.
2. Create Cosmos DB for NoSQL and Blob Storage with the database/container names described above.
3. Create a Stream Analytics job, configure its input and both outputs, and save the aggregation query.
4. Start the Stream Analytics job and run the simulator. Allow five-minute windows to close and verify both outputs. Run the simulator at least 30 minutes for testing.
5. Install the dashboard dependencies with `npm install`, configure the local `.env` using a Cosmos DB read-only key and start the application with `npm start`.
6. Create an App Service, configure Cosmos DB settings and enable `SCM_DO_BUILD_DURING_DEPLOYMENT=true`. Deploy a ZIP containing the application files with POSIX-style paths. See the dashboard repository for the deployment steps.

## Results and Analysis

The following readings were observed on the deployed Azure dashboard for the five-minute window ending at 22:25 Ottawa time on December 10, 2026.

| Location | Average ice (cm) | Average surface (°C) | Reading count | Status |
| --- | ---: | ---: | ---: | --- |
| Dow's Lake | 34.8 | -5.7 | 27 | Safe |
| Fifth Avenue | 27.7 | -1.9 | 27 | Caution |
| NAC | 20.9 | 0.5 | 27 | Unsafe |

The dashboard reported Online and the overall simulated safety status was Unsafe, consistent with the NAC measurements. The history view displayed 18 aggregated records across three locations. A complete uninterrupted five-minute window would contain approximately 30 readings per location at a nominal 10-second interval. The observed 27 readings are slightly below that target; sequential transmission and processing overhead may contribute, but the cause was not measured. The UI refreshes every 30 seconds, while new aggregated data is produced every five minutes. No formal latency or load benchmark was performed.

### Required screenshots

| Evidence | Screenshot |
| --- | --- |
| 1. Registered devices | [IoT Hub devices](screenshots/01-iot-hub-devices.png) |
| 2. Telemetry received | [IoT Hub metrics](screenshots/02-iot-hub-metrics.png) |
| 3. Stream Analytics SQL | 1.[Stream Analytics Query Part 1](screenshots/03-stream-analytics-query(1).png) 2.[Stream Analytics Query Part 2](screenshots/03-stream-analytics-query(2).png) 3.[Stream Analytics Query Part 3](screenshots/03-stream-analytics-query(3).png) |
| 4. Running job | [Job status](screenshots/04-stream-analytics-running.png) |
| 5. Aggregated documents | [Cosmos DB Data Explorer](screenshots/05-cosmos-db-data.png) |
| 6. Historical files | [Blob Storage archive](screenshots/06-blob-storage-files.png) |
| 7. Local web app | [Local dashboard](screenshots/07-dashboard-local.png) |
| 8. Cloud deployment | [Azure dashboard](screenshots/08-dashboard-azure.png) |

![Azure dashboard with current data](screenshots/08-dashboard-azure.png)

### Stale data test and recovery

At 21:59 ET, the newest aggregation was from 21:25 ET. All three locations displayed Unknown and the system displayed Degraded. After new telemetry was processed, the dashboard showed a 22:00 aggregation at 22:02 ET, and the system returned to Online with Safe, Caution and Unsafe labels. This demonstrates the distinction between connectivity to Cosmos DB and availability of fresh readings.

[Stale data screenshot](screenshots/dashboard-stale-data.png) | [Recovery screenshot](screenshots/07-dashboard-local.png)

## Challenges and Solutions

### ZIP deployment on Linux

The initial ZIP deployment failed with HTTP 400. Oryx detected Node.js 22 and installed 88 packages successfully, but the file-copy stage failed with `rsync` code 23 and `Invalid argument (22)` on paths such as `public\app.js`. The Windows-created archive had backslashes in its entry names. Recreating the archive with Python `zipfile` and `Path.as_posix()` produced forward-slash paths. Deployment then succeeded and the live Azure dashboard displayed current data.

[Initial deployment error](screenshots/deployment-error.png)

### Reflection

The implementation illustrates the separation of ingestion, stream processing, archival, query storage and presentation. Refreshing a dashboard is not the same as producing new aggregates, and checking the window timestamp prevents stale data from being mistaken for current conditions. The safety thresholds are for this course simulation only; a real safety system would require validated sensing, stricter safety criteria and operational safeguards.

## AI Tools Disclosure

ChatGPT was used to assist with architecture planning, drafting the Python simulator, Stream Analytics query, dashboard code, documentation and deployment troubleshooting. I configured the Azure resources, ran the simulator, tested the application, investigated the deployment logs and verified the resulting Azure dashboard. Before submission, I will review the code and documentation and describe any additional modifications or verification I personally performed. The submitted work must reflect my own understanding.

## References

- [Azure IoT Device SDK for Python](https://github.com/Azure/azure-iot-sdk-python)
- [Azure Stream Analytics documentation](https://learn.microsoft.com/en-us/azure/stream-analytics/)
- [Azure Cosmos DB documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/)
- [Azure Blob Storage documentation](https://learn.microsoft.com/en-us/azure/storage/blobs/)
- [Azure App Service documentation](https://learn.microsoft.com/en-us/azure/app-service/)
- [Express documentation](https://expressjs.com/)
- [Chart.js documentation](https://www.chartjs.org/docs/latest/)
