## Route Optimization for Vehicle Routing Problems
Vroom is an open-source software designed for solving vehicle routing problems (VRP) efficiently. It provides fast and scalable solutions for optimizing delivery routes, ride-sharing logistics, and other transportation-related challenges.

## Local deployment
To set up a local environment to work with our system, spin up a container as described here [docker-vroom](https://github.com/VROOM-Project/vroom-docker)

Let's asome that we setup Vroom in a docker compose file like this:
```yaml
#! .docker/docker-compose.infra.yaml

services:
  # [...]
  vroom:
    image: ghcr.io/vroom-project/vroom-docker:v1.14.0
    ports:
      - 2525:3000
    volumes:
      - ./infra/vroom:/conf
    environment:
      VROOM_ROUTER: <CHOOSE_YOUR_VROOM_ROUTER> # ors, orsm, valhalla 
    networks:
      - app-network
    deploy:
      resources:
        reservations:
          cpus: "1"
          memory: 50m
        limits:
          cpus: "1"
          memory: 50m
networks:
  app-network:
    driver: bridge
```

Then the green ecolution configuration would look like this:
```yaml
#! config/config.<env>.yaml
routing:
    start_point:
        - 9.434764259345679
        - 54.768731253913806
    end_point:
        - 9.434764259345679
        - 54.768731253913806
    watering_point:
        - 9.434764259345679
        - 54.768731253913806
    valhalla:
        host: http://localhost:8002
        optimization:
            vroom:
                host: http://localhost:2525
```

`start_point`, `end_point` and `watering-point` are needed to optimize the route with vroom. Here, `valhalla` is used. Each Routing Provider in the green ecolution system get a optimization parameter, which will prefer to the vroom instance