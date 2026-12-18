# Airline_Planning_2

time horizon: rounding does not matter, will round up to end of stage

pax alloc: optimise for direct pax then add trf pax as extra profit

demand is cumulative for 3 hours (t-2, t-1, t) until time of flight

1. import data: demand, aircraft parameters
2. additional conditions: TAT extension
3. calculate distance matrix
4. calculate block time per aircraft per route: generates a 'step' range of time steps that each flight leg takes
5. calculate revenue (yield) matrix
6. calculate cost matrix
7. calculate cost per aircraft per route
8. create time-space basis
9. calculate hourly demand per time step
10. dynamic programming loop: backwards from last time step at hub, consider flights to hub from all airports that would land at time step. calculate profit based on demand (up to 3 h cumulative) and yield per route and aircraft type
* loop through available aircraft and subtract demand (changing order should give different result)
--> Determine: optimal number and type of aircraft; the routing of each aircraft; corresponding departure times and block times

Given the direct flow network, add additional transfer passengers as profit.
