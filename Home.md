# Rebalanser - Getting Started

Balance activity over a group of resources within a group of nodes. Each node in the group gets dynamically assigned the resources it is responsible for.

## Use cases

- Create Kafka-like "consumer groups" with messaging technologies like RabbitMQ, SQS, etc.
- Consume a group of resources such as file shares, FTPs, S3 buckets between the instances of a scaled out application.
- Create an application cluster that consumes a single resource in a highly available manner. The cluster leader (Coordinator) consumes the single resource and the slaves (Followers) remain idle in backup in case the leader dies.

## Concepts

Rebalanser is a code library. When a RebalanserContext starts, it acts as a node in a Resource Group. A resource group is a group of nodes that collaborate to consume a group of resources. An example would be like Kafka's consumer groups where a group of consumers consume the partitions of a given topic.

When a node becomes active it notifies the other nodes. One node is the Coordinator and the rest are Followers. The Coordinator has the job to monitor the coming and going of other consumers and of resources.

Whenever there is a change in consumers and/or resources, a rebalancing is triggered:

1. The Coordinator orders all Followers to stop activity.
2. Once activity has stopped the Coordinator distributes the resource identifiers equally between the Followers and itself.
3. The final step is that the Coordinator notifies each Follower of the resources it has been assigned and can start its activity (consuming, reading, writing etc).

Leader election determines who the Coordinator is. If the Coordinator dies, then a Follower takes its place. Coordination between nodes is performed within the Rebalanser code library and a central data store, currently either SQL Server or Hashicorp Consul (in development).

## Backends

- SQL Server
- Consul (in development)
- Etcd, PostgreSql, MySql (planned)

## Installation (SQL Server Backend)

1. Add Rebalanser.SqlServer to your application via nuget.org
2. Create the three tables by executing the SQL scripts found in the [environment](https://github.com/Vanlightly/Rebalanser/tree/master/environment) folder of the repository. You can create a dedicated database or use the existing database of the application.
3. Create a Resource Group that represents the group of resources you want to consume. See the scripts below.
4. Create a Resource for each resource that exists in the group.

Resource Groups consist of the following fields that you must specify (the rest are for the Rebalanser library):
- ResourceGroup: The name of the group
- LeaseExpirySeconds: The resource group consists of one Coordinator node and the rest are Followers. The Coordinator is the node that successfully gets granted a lease, it must then renew the lease periodically in order to remain the leader. This field sets the number of seconds until the lease expires. It also is used to detect the death of Followers. All nodes send a keep alive using the HeartbeatSeconds field period. For Followers in the active state, after the LeaseExpirySeconds period has elapsed without update of the LastKeepAlive field in the Clients table, the Follower is deemed dead by the Coordinator.
- HeartbeatSeconds: Sets the lease renewal and node keep alive cadence.

The below script creates a Resource Group called MyConsumerGroup which consists of five queues call MyQueue1 through MyQueue5
```
INSERT INTO [RBR].[ResourceGroups]([ResourceGroup],[LeaseExpirySeconds], [HeartbeatSeconds])
VALUES('MyConsumerGroup',60, 25);

INSERT INTO [RBR].[Resources]([ResourceGroup],[ResourceName])
VALUES
('MyConsumerGroup','MyQueue1'),
('MyConsumerGroup','MyQueue2'),
('MyConsumerGroup','MyQueue3'),
('MyConsumerGroup','MyQueue4'),
('MyConsumerGroup','MyQueue5')
```
## Code Example

A simple console application.

```csharp
using Rebalanser.Core;
using Rebalanser.SqlServer;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

namespace ExampleWorkerApp
{
    public class WorkerTask
    {
        public CancellationTokenSource Cts { get; set; }
        public Task Worker { get; set; }
    }

    class Program
    {
        private static List<WorkerTask> workerTasks;

        static void Main(string[] args)
        {
            Providers.Register(new SqlServerProvider("Server=(local);Database=MyWorkerApp;Trusted_Connection=true;"));
            RunAsync().Wait();
        }

        private static async Task RunAsync()
        {
            workerTasks = new List<WorkerTask>();

            using (var context = new RebalanserContext())
            {
                context.OnAssignment += (sender, args) =>
                {
                    var queues = context.GetAssignedResources();
                    foreach (var queue in queues)
                        StartConsumingQueue(queue);
                };

                context.OnCancelAssignment += (sender, args) =>
                {
                    LogInfo("Consumer subscription cancelled");
                    StopAllWork();
                };

                context.OnError += (sender, args) =>
                    LogInfo($"Error: {args.Message}, automatic recovery set to: {args.AutoRecoveryEnabled}, Exception: {args.Exception.Message}");

                await context.StartAsync("MyConsumerGroup", new ContextOptions() { AutoRecoveryOnError = true, RestartDelay = TimeSpan.FromSeconds(30) });

                Console.WriteLine("Press enter to shutdown");
                while (!Console.KeyAvailable)
                    await Task.Delay(100);

                StopAllWork();
                Task.WaitAll(workerTasks.Select(x => x.Client).ToArray());
            }
        }

        private static void StartConsumingQueue(string queueName)
        {
            LogInfo("Subscription started for queue: " + queueName);
            var cts = new CancellationTokenSource();

            var task = Task.Factory.StartNew(() =>
            {
                // start consuming queue and processing messages
                // ...
                // ...
            }, TaskCreationOptions.LongRunning);

            workerTasks.Add(new WorkerTask() { Cts = cts, Worker = task });
        }

        private static void StopAllWork()
        {
            foreach (var ct in workerTasks)
                ct.Cts.Cancel();
        }

        private static void LogInfo(string text)
        {
            Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss,fff")}: INFO  : {text}");
        }

        private static void LogError(string text)
        {
            Console.WriteLine($"{DateTime.Now.ToString("hh:mm:ss,fff")}: ERROR  : {text}");
        }
    }
}
```


