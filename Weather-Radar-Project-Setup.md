PROJECT SETUP:

>Please make sure below ports are available and not already used by another process.
>If so , kill them before proceeding with the setup.

>Angular UI : Port 4200
>Api Gateway : Port 4300
>Weather Cache Service: Port 4400
>Weather Api:Port 4600
>Docker Redis: Port 6379
>User Api: Port 4700

>Prerequisites: Docker desktop application must be installed.

* Step 0: git clone -b main-project1 git@github.com:airavata-courses/SuperNova.git

* Step 1: cd SuperNova/Project1-WeatherRadar/

* Step 2: (Create Network if not already created)<br>
  docker network create weather-radar-net

* Step 1: Build WeatherApi
  cd weather-api
  docker build -t supernova/weather-radar-api-app .

* Step 2: Run Weather Api Service
  docker run -d --net weather-radar-net --name weather-radar-api-app -p 4600:4600/tcp supernova/weather-radar-api-app:latest
  cd ..

Step 3: Pull Redis Image
docker pull redis

Step 4: Run Redis Image
docker system prune --all --force --volumes
docker run -d --net weather-radar-net --name weather-cache-redis -p 6379:6379 -d redis --save 60 1 --loglevel warning

Step 5: Build weather cache app
cd weather-cache
docker build -t supernova/weather-cache-app .

Step 6: Run weather cache app
docker run -d --net weather-radar-net --name weather-cache-app -p 4400:4400/tcp supernova/weather-cache-app:latest
cd ..

Step 7: Build User Api
cd user-Api
docker build -t supernova/user-api-app .

Step 8: Run User Api
docker run -d --net weather-radar-net --name user-api-app  -p 4700:4700/tcp supernova/user-api-app:latest
cd ..


Step 9: Build gateway service
cd weather-radar-gateway
docker build -t supernova/weather-radar-gateway-app .

Step 10: Run gateway service
docker run -d  --net weather-radar-net --name weather-radar-gateway-app -p 4300:4300/tcp supernova/weather-radar-gateway-app:latest
cd ..


Step 11: Build Weather Radar UI
cd weather-radar-ui
docker build -t supernova/weather-radar-ui-app .

Step 12: Run Weather Radar UI
docker run -d --net weather-radar-net --name weather-radar-ui-app -p 4200:4200/tcp supernova/weather-radar-ui-app:latest

Note:  Wait for 1 min, till angular ui gets compiled and runs inside docker.
