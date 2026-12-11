# Haulivo — proposed AWS architecture

Haulivo is designed on AWS to ingest live vehicle data, run geospatial predictions at fleet scale and keep each operator's routes and customers private.

## Request flow

1. Telematics
2. Amazon Kinesis
3. Amazon S3
4. SageMaker AI
5. AWS Lambda
6. DynamoDB
7. Dispatcher
8. Bedrock update

## Services

### Amazon SageMaker AI

**Role:** Train and host trip-duration models

Trains duration and risk models on each fleet's GPS history, loading logs and dwell times, evaluating every version against recent trips before it scores live ones.

### Amazon Kinesis

**Role:** Stream vehicle positions

Ingests GPS pings and telematics events in real time so in-progress trips update their predicted arrival as they move.

### Amazon Location Service

**Role:** Routes and geofences

Provides route geometry, distances and geofences for depots and customer sites, used to measure dwell time and route progress.

### Amazon S3

**Role:** Store trip history

Keeps historical trips, GPS traces and dispatch records encrypted at rest, partitioned per fleet for model training.

### AWS Lambda

**Role:** Score and route alerts

Scores planned and in-progress trips, attaches reason codes and pushes at-risk deliveries to the dispatch board.

### Amazon DynamoDB

**Role:** Keep trips, flags and decisions

Stores predictions, flags, dispatcher decisions and audit events with fast reads for the live board.

### Amazon Bedrock

**Role:** Draft customer updates

Drafts customer ETA updates and weekly performance summaries from confirmed data, always edited by a dispatcher before sending.

## Principles

- **Your routes stay yours** — Fleet data is isolated per operator and never used to train another customer's models.
- **Predictions with ranges** — Every ETA comes with a range so dispatchers know how sure it is.
- **Pay per active vehicle** — Costs follow fleet size, not idle infrastructure.

## Safeguards

- **Dispatchers decide** — Haulivo suggests schedule and route changes. A dispatcher approves every one.
- **Reasons on every flag** — Each risk flag shows whether loading, road or dwell time is driving it.
- **Not a driver scorecard** — Predictions are about trips and sites. They are never used to rank or discipline drivers.
- **Location data protected** — Vehicle positions are encrypted, access-controlled and retained only as long as agreed.

## MVP scope

We start with one depot and its main routes. Haulivo learns from a few months of GPS and dispatch history, predicts arrival risk for planned trips, and your dispatchers review every flag.

- GPS and dispatch history import
- Trip duration predictions
- Arrival-window risk flags
- Dispatch board with reasons
- Weekly delivery performance report
