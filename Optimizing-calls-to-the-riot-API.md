One of our constraints is the number of calls we can make to the riot API. regardless of whether we are in "Development" or "Production" mode (the latter allows more calls) we aim to minimize the total number of calls that we make to the API. the API limits us in effect as "X calls every Y seconds" so, in essence, we want to do 2 things:

1. Make sure we do not surpass our limit. This is made harder due to the fact that we have several independent components (i.e. applications) running, all making calls to the API. We need to throttle the calls to the API in a distributed manner
2. Make sure we can get as much information as we can from the API by making the least amount of calls.

## Throttling the calls in a distributed manner
Generally, in order to not make more calls than we are allowed we need make sure that we call the API only once every Y/X seconds. if we make more calls than that then we are passing our allowed limit.
Actually, we can make calls a bit more frequently since we can account for the network time taken to actually call the api. Currently i am experimenting with calling the API every (Y/X - roundtrip (the time taken to receive the call back) seconds)
In order to throttle the calls in a distributed manner i am using Redis to synchronize between the clients.
The general idea is to use a variant of the "redlock" algorithm (https://redis.io/topics/distlock). The basic idea here is that each client tries to "lock" a certain Redis key with a random integer (with some expiration time, in case something bad happens). Once a lock is acquired, the client polls the "lastApiTimeCall" resource from Redis which contains the last time the riot API was called. The client then blocks until it is allowed to make a call itself. Once the call returns the client inserts a new value to "lastApiTimeCall" and releases the lock.

## Minimizing calls to the RIOT API

### In regard to obtaining summoner ids
Redis will keep a list of matches and summoners that were already processed while fetching summoner basic data.
If a match that was already processed is found when processing a new match list for a summoner that match will NOT be inserted in the queue.
If a summoner that was already processed is found when processing a new match that summoner will NOT be inserted in the queue.

### In regard of obtaining match data for boosted summoners
Once we have calculated our boosted summoners we need to obtain the full match data for each summoner. Some summoners may have played together in a match so there is no need to call that match twice. Taking the "boosted summoners" result we make a map of match -> List(Boosted Summoners). we then call the API for these matches only and process them for each summoner by itself