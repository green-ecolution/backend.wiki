In order to use the system, multiple services are required:

## Routing Services
Currently, two routing services are implemented:
- [Valhalla](https://github.com/valhalla/valhalla): Routing engine that provides fast and customizable route planning
- [ORS](https://github.com/GIScience/openrouteservice) (openrouteservice): Routing platform that provides directions, geocoding, and route 
optimization for various transportation modes using OpenStreetMap data

Routing optimization is then done by [Vroom](https://github.com/VROOM-Project/vroom). Vroom is an optimization tool for vehicle routing and scheduling, supporting constraints like time windows and capacities.

## Database Service
As a database provider, the project currently support [Postgress](https://github.com/postgres/postgres) with [Postgis](https://github.com/postgis/postgis) as an extension. This allows storing of tree, sensor, vehicles etc. data and also geospatial data.

## OICD Service
The OpenID Connect Provider is [keycloack](https://github.com/keycloak/keycloak). keycloack is an identity and access management (IAM) solution that provides single sign-on (SSO), authentication, and authorization for applications.

## S3
S3 is a storage service. It is used to store data like watering plans. The project implements [minIO](https://github.com/minio/minio) which is fully compatible with S3 API.

## Messaging protocol
[MQTT](https://github.com/mqtt) (Message Queuing Telemetry Transport) Integration: Lightweight messaging protocol designed for low-bandwidth or unreliable networks, commonly used in IoT.
