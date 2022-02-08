PROJECT SETUP:

* Step 0: (Create Network is not already)
  docker network create weather-radar-net

* Step 1: Build WeatherApi
  docker build -t supernova/weather-radar-api-app .

* Step 2: Run Weather Api Service
  docker run -d --net weather-radar-net --name weather-radar-api-app -p 4600:4600/tcp supernova/weather-radar-api-app:latest

* Step 3: Pull Redis Image
  docker pull redis

* Step 4: Run Reddis Image
  docker run -d --net weather-radar-net --name weather-cache-redis -p 6379:6379 -d redis

* Step 5: Build weather cache app
  docker build -t supernova/weather-cache-app .

* Step 6: Run weather cache app
  docker run --net weather-radar-net --name weather-cache-app -p 4400:4400/tcp supernova/weather-cache-app:latest

* Step 7: Build User Api
  docker build -t supernova/user-api-app .

* Step 8: Run User Api
  docker run -d --net weather-radar-net --name user-api-app  -p 4700:4700/tcp supernova/user-api-app:latest

* Step 9: Build gateway service
  docker build -t supernova/weather-radar-gateway-app .

* Step 10: Run gateway service
  docker run --net weather-radar-net --name weather-radar-gateway-app -p 4300:4300/tcp supernova/weather-radar-gateway-app:latest

* Step 11: Build Weather Radar UI
  docker build -t supernova/weather-radar-ui-app .

* Step 12: Run Weather Radar UI
  docker run -d --net weather-radar-net --name weather-radar-ui-app -p 4200:4200/tcp supernova/weather-radar-ui-app:latest
