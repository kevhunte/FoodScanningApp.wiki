Welcome to the FoodScanningApp wiki!

## Running project with Docker

* Initializing both Backend & Cassandra (**First Time Only**): `docker-compose up -d --build`
* Running both Backend & Cassandra (**After Initialization**): `docker-compose up -d`
* Stopping both Backend & Cassandra: `docker-compose down`
* Running tests for Backend:
  1. `docker exec -it foodscanningbackend bash`
  2. Either `npm run test-e2e` or `npm run test-unit`