As a user, I want to be able to understand what would be the costs of services if different options for providers are used (AWS, Azure, GCE, others)

For example, a user is willing to perform a V2V migration of workloads into the cloud (or out of it). There are different options available (AWS, Azure, GCE, OpenStack).

The user has a historical view of the metrics related to the VM that he is willing to migrate, and wants to know the best option to place them (or is using the forecasting use case to calculate what would be the case in the future).

1. For each cloud, the system calculates the inventory and metrics that are closer to the desired performance (i.e. mapping flavours between clouds, calculating networking and storage costs with the new structure).
2. It finds the price plan that includes all costs for the different options
2. For each cloud, it calls the rating engine with the information needed to rate.
3. It gets the result of the calculation for each cloud, what can be used anywhere else