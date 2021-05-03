# Cassandra DB

### Link to install Docker
[Docker Desktop](https://www.docker.com/products/docker-desktop)

### Docker commands for Cassandra DB
* Initialize Cassandra (**FIRST TIME ONLY**) `docker-compose up -d --build foodscanningdb`
  * This will also start Cassandra for you
* Start Cassandra (**AFTER INITIAL SETUP**) `docker-compose up -d foodscanningdb`
* Stop Cassandra `docker-compose stop foodscanningdb`
* Reset Database (**CASSANDRA MUST BE STOPPED**) `docker volume rm foodscanningdata`
  * You must run initialization command after resetting the database.