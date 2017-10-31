Recently I've been playing with Frank's timely data engine (https://github.com/frankmcsherry/timely-dataflow). There are several good things on timely. Most important of all, due to the lite-weighted design and Rust, it is very efficient, or as Frank suggests, "COST-effective". Please look into some experimental figures posted by Frank (https://github.com/frankmcsherry/dataflow-join). Additionally, it is one of the most flexible data engines available, as it does not constraint to some "well-defined" programming models (e.g. "BSP"), which means that we can dig more into the engine itself without too much justifying the "API" delicacy. As a result of that, we can simulate most of the computatations with competitive performance gains. 

But the drawback is obvious. No documentation. The only trustworthy reading materials are Frank et al.'s [prototyped paper](https://www.google.com.au/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjume-3hpjXAhWHJpQKHSZDAS0QFggtMAA&url=http%3A%2F%2Fsigops.org%2Fsosp%2Fsosp13%2Fpapers%2Fp439-murray.pdf&usg=AOvVaw1MkAXpvXcd83tYR0HQ9Lkt), and some use cases related to his posts (thanks for his industrial work). But apparently, the correct usage of these interfaces is still buried within these use cases. That reveals several motivations of starting this writings. On the one side, I want to keep myself from making the same mistakes that I've made while learning to program with timely. On the other side, it can hopefully serve as a guide book for those who want to use timely to do some interesting work.

Timely is coded with [Rust](https://www.rust-lang.org/en-US/), so before moving forward, one might want to look into some special features of [Rust](https://doc.rust-lang.org/book/second-edition/). While Rust is designed for efficient and reliable system-oriented programming, it is very serious about type conversion, ownership and lifetime. If you are from Java or Python, you may experience a certain period of pain fighting with the most-restrictive-ever compiler. If you are from C/C++, you may have a good intuition of ownership and lifetime already, which shall very much ease the suffer. 

# The entry interfaces
All timely program must start by calling `timely::execute(configuration, function)`, where `configuration` basically defines how many workers (`-w`), processors (`-p`) etc, and `function` specifies the main execution logic, which is often in the form of `closure` ([ref](https://doc.rust-lang.org/book/second-edition/ch13-01-closures.html)). There are several types of entry interfaces, which I think is a bit confused to use at the beginning. 

1. `timely::execute(config: Configuration, func: F)`: The configuration specifies the number of workers threads like: `timely::Configuration::Process(3) // i.e. 3 workers`. 
2. `timely::example(func: F)`: This is an external wrapper of `timely::execute(timely::Configuration::Thread, func: F)`, which means you only use one thread for the process. This function is often useful while debugging the toy examples. 
3. `timely::execute_from_args(args: Iter, func: F)`: This is the most flexibale and commonly used interface, which allows the user to configure: (1) `-w, --workers`: number of per-process worker threads; (2) `-n, --processes`: number of processes involved in the computation; (3) `-p, --process`: identity of this process (`0 .. n`); (4) `-h, --hostfile`: a text file whose lines are "hostname:port" in order of process id. The following example use two hosts, each using two threads as workers: 
```
% cat host_file.txt
host0: port0
host1: port1

// execute from each host
host0% cargo run --example -w 2 -n 2 -h host_file.txt -p 0
host1% cargo run --example -w 2 -n 2 -h host_file.txt -p 1
```
# The dataflow canvas
Timely is a dataflow engine, in which the data will be intially handled with the `input` operator (the `source`), and go through transformations via a set of pre-defined operators, and finally get consumed by the `output` operator (the `sink`). In timely dataflow, the data presents in the form of `stream`, considering that it is originally designed for streaming data processing. Every operator will receive a certain number of input data steams and produce certain output streams. The dataflow programming is like drawing on the canvas (and thus dataflow canvas). The user first draws on the canvas the operators as nodes and define their mutural chains under some constraints as edges. Then the user only need to feed in the input and decide how to consume the output. The dataflow programming is becoming popular, especially so when Google uses it for its well-known machine (deep) learning engine [TensorFlow](https://www.tensorflow.org/). 

Timely uses the following interfaces to create the dataflow canvas: 
```
worker::dataflow<T, R, F>(func: F) -> R {..}
```
The `func` serves as the "canvas" to draw the operators and data flows. `T` here defines the type of the Timestamp. Here I want to jump out of the discussion of the interface and say something about Timestamp.

Timestamp is one of the most important concepts in timely, which is used to control to data flow to behave more like a batching processing or streaming processing, or both. Batching processing, as the name suggests, is to process a batch of data at once and has been widely used due to the simple logic. Typical batch processing engines include Hadoop (MapReduce), Giraph (Pregel) etc. As the data has been produced in such an astonishing pace, and sometimes it is required the data to be processed in time (timely). Therefore, streaming processing shows off on the stage. Most of the current engines are one-directional, either batching or streaming, and if you want to have both processing capabilities, it always means a combine of multiple existing data engines, which in turn means an increase of complexities and risks of failures. Timely emerges to close this gap. The idea is fairly simple: giving each data a timestamp, and streaming processing is nothing but triggering the process **once the time elapses**, and batch processing is triggering the process when **a certain amount of time elapses**. Timely uses a notification mechanism to control the logic, which can be brieved as: a downstream operator can use `ON_NOTIFY(T)` to claim that it will advances the process once all data from the upstream operators before `T` has been received. Simulteneously, the upstream operators will claim that they have completed and sent the data before `T` by calling `NOTIFY_AT(T)`. Detailed theory can be found [here](https://cs.stanford.edu/~matei/courses/2015/6.S897/readings/naiad.pdf). 



