In order to use the system, multiple services are required:
- [MQTT](https://github.com/mqtt) (Message Queuing Telemetry Transport) Integration: Lightweight messaging protocol designed for low-bandwidth or unreliable networks, commonly used in IoT
- [Postgress](https://github.com/postgres/postgres): Database to store trees, vehicles etc.
- [Valhalla](https://github.com/valhalla/valhalla): Routing engine that provides fast and customizable route planning
- [ORS](https://github.com/GIScience/openrouteservice) (openrouteservice): Routing platform that provides directions, geocoding, and route 
optimization for various transportation modes using OpenStreetMap data
- [Vroom](https://github.com/VROOM-Project/vroom): Optimization tool for vehicle routing and scheduling, supporting constraints like time windows and capacities.
- [minIO](https://github.com/minio/minio): Object storage solutions compatible with the S3 API
- [keycloack](https://github.com/keycloak/keycloak): Identity and access management (IAM) solution that provides single sign-on (SSO), authentication, and authorization for applications
