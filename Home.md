# Simulation Engine

The core part of the simulation engine can be described as a series of asynchronous tasks that are defined using Java's new Virtual Threads concept. Similar to co_routines, virtual threads allow you to sleep in a nonpolling matter. The inner workings of the simulation engine can be described using the following Concurrency Diagram.

![mto_simulation_engine_concurrency_model](https://github.com/arsalan-anwari/tno-code-assignment/assets/128230351/75bab5d6-91a8-4d01-8cb3-965e168e80bb)

Here you can see that the `Radar Task` is the producer and the `IFF Task` the consumer. The `Missle Tasks` is separated from the IFF task as its operations are independent of the two other tasks. Periodically the `Radar Tasks` sends a preprocessed Radar Sample to the `IFF Task` which sends a notification back. Both tasks require mutual communication to ensure the data has been sent successfully. 

Upon successful data transmission the `IFF Task` performs an IFF check using an algorithm and sends a message to the `Missle Task` asynchronously. 

The `Missle Task` does nothing the majority of the time, but wakes up upon receiving a message from the `IFF Task`.

If the engine crashes or the user manually stops the simulation an event is sent to all active tasks and they close gracefully.  

## Custom simulation tasks

In the `README.md` it was mentioned that the library allows (and expects) you to define custom simulation tasks. This can be done by supplying the Simulation Engine with a `record SimulationTask<F_in, F_out>( int period_ms, Function<F_in, F_out> task ) {};`. This record contains both the polling rate and the logic that needs to be executed. You can ensure that the Simulation Engine handles the rest for you. 

It is recommended to keep these custom tasks simple and nonpolling (meaning no infinite loops or recursion). Using synchronization mechanisms like locks, flags, queues, etc within this task or using private mechanisms within the Simulation Engine is also not recommended.  

The prototype for each task is defined as follows:
- Radar Task := `(RadarSample sample) -> RadarSample { ... }`  
- IFF Task := `(RadarSample sample) -> Boolean { ... }`  
- Missle Task := `(Integer randomSeed) -> MissleEvent{ ... }`  

Some expected logic for these tasks can be:
- Radar Task: Correct data errors using ECC code with sophisticated ECC algorithm.
- IFF Task: Take the most recent RadarSample and check its data pattern to determine if it is an Enemy. Optionally modify sample data to influence how the random seed is generated based on the data pattern.
- Missle Tasks: Based on a random seed of the IFF thread, calculate the probability of a hit. Report `MissleEvent.HIT` or `MissleEvent.MISS`

