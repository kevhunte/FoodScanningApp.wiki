# Cassandra DB

### Link to install Docker
[Docker Desktop](https://www.docker.com/products/docker-desktop)

### Docker commands for Cassandra DB
* Start Cassandra (**FIRST TIME ONLY**) `docker-compose up -d --build`
* Start Cassandra (**AFTER INITIAL SETUP**) `docker-compose up -d`
* Stop Cassandra `docker-compose down`
* Reset Database (**CASSANDRA MUST BE STOPPED**) `docker volume rm foodscanningdata`