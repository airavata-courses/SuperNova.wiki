PROJECT SETUP:

> Please make sure below ports are available and not already used by another process.
> If so , kill them before proceeding with the setup.

> Angular UI : Port 4200<br>
> Api Gateway : Port 4300<br>
> Weather Cache Service: Port 4400<br>
> Weather Api:Port 4600<br>
> Docker Redis: Port 6379<br>
> User Api: Port 4700<br>

>Prerequisites: Docker desktop application must be installed.

* Step 0.0: git clone -b main-project1 git@github.com:airavata-courses/SuperNova.git

* Step 0.1: cd SuperNova/Project1-WeatherRadar/

* Step 0.2: (Create Network if not already created)<br>
  docker network create weather-radar-net

* Step 1.1: Change Directory<br>
  cd weather-api<br>
* Step 1.2: Build WeatherApi<br>
  docker build -t supernova/weather-radar-api-app .

* Step 2.1: Run Weather Api Service<br>
  docker run -d --net weather-radar-net --name weather-radar-api-app -p 4600:4600/tcp supernova/weather-radar-api-app:latest<br>
* Step 2.2: Change Directory<br>
  cd ..<br>

* Step 3: Pull Redis Image<br>
  docker pull redis

* Step 4.1: Redis Clean Volumnes<br>
  docker system prune --all --force --volumes<br>
* Step 4.2: Run Redis Image<br>
  docker run -d --net weather-radar-net --name weather-cache-redis -p 6379:6379 -d redis --save 60 1 --loglevel warning

* Step 5.1: Change Directory<br>
  cd weather-cache<br>
* Step 5.2: Build weather cache app<br>
  docker build -t supernova/weather-cache-app .

* Step 6.1: Run weather cache app<br>
  docker run -d --net weather-radar-net --name weather-cache-app -p 4400:4400/tcp supernova/weather-cache-app:latest<br>
* Step 6.2: Change Directory<br>
  cd ..

* Step 7.1: Change Directory<br>
  cd user-Api<br>
* Step 7.2: Build User Api<br>
  docker build -t supernova/user-api-app .

* Step 8.1: Run User Api<br>
  docker run -d --net weather-radar-net --name user-api-app  -p 4700:4700/tcp supernova/user-api-app:latest<br>
* Step 8.2: Change Directory<br>
  cd ..

* Step 9.1: Change Directory<br>
  cd weather-radar-gateway<br>
* Step 9.2: Build gateway service<br>
  docker build -t supernova/weather-radar-gateway-app .

* Step 10.1: Run gateway service<br>
  docker run -d  --net weather-radar-net --name weather-radar-gateway-app -p 4300:4300/tcp supernova/weather-radar-gateway-app:latest<br>
* Step 10.2: Change Directory<br>
  cd ..

* Step 11.1: Change Directory<br>
  cd weather-radar-ui<br>
* Step 11.2: Build Weather Radar UI<br>
  docker build -t supernova/weather-radar-ui-app .

* Step 12: Run Weather Radar UI<br>
  docker run -d --net weather-radar-net --name weather-radar-ui-app -p 4200:4200/tcp supernova/weather-radar-ui-app:latest

> Note:  Wait for 1 min, till angular ui gets compiled and runs inside docker.

* [For User Guide Click Here](https://github.com/airavata-courses/SuperNova/blob/dev-wiki-data/wiki/wiki_images/Functional%20Specification.pdf)
