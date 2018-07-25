## HeartbeatSeconds

Having a low value for HeartbeatSeconds will make rebalancing trigger faster. If you have a large number of application instances (nodes), it will also place more load on your data store (SQL Server for example). If you have a large number of application instances in your group and a very low HeartbeatSeconds value then make sure you measure the impact.


## LeaseExpirySeconds

The LeaseExpirySeconds value must be higher than the HeartbeatSeconds value. I recommend at least double. If the two values are closer together then things like GC pauses or network latency could trigger a rebalancing even though no nodes have died.

If you make the value very large then rebalancing will be triggered after a long delay. So there is a balance between HeartbeatSeconds and LeaseExpirySeconds, depending on what you want to optimize for.

## Debugging - Single Application

When your application is in break mode during debugging, the RebalanserContext is paused as well. Normally you will be running a single application which means there are no Followers who could take over as Coordinator during that time. So effectively there is no impact when running a single application.

## Debugging - Application in Cluster

However, if you are adding break points to an application that is part of a cluster of applications in the same Resource Group, then breaking execution for longer than LeaseExpirySeconds will result in a rebalancing, and if your application is the coordinator, then it will lose its leadership.

NOTE: that when in break mode, if you have an active connection to a resource then Rebalanser could allow two nodes to connect to the same resource. This is because the cluster will believe your application dead due to lack of keep alives, and your resource will be assigned to a different node. That node will start using that resource, meanwhile your application while in break mode, is still connected.