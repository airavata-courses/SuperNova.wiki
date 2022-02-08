**Endpoint:** /weatherApi/plot

**Method:** GET<br>
**Purpose:**
Implement cache middleware API between gateway and backend weather API using Redis key-value store.
Gateway API will send the user request to the cache service. If the cache service has a response stored in Redis then it will immediately revert, otherwise, the cache service will send the user request to the backend weather API, store the response from backend API in Redis and forward the response to the gateway.


**Endpoint:** /weatherApi/querystatus

**Method:** POST<br>
**Purpose:**
Implement query status endpoint in cache microservice. This endpoint will take user request JSON and return that JSON by adding the status element if the query response is present, in process, or absent in the Redis cache.