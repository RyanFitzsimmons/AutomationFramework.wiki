# Automation Framework
Is a framework to assist in creating modular restartable code. 
## Terms
* Kernel / Job - A kernel is the implementation, a job is a running instance of a kernel.
* Module / Stage - A module is the implementation, a stage is a running instance of a module.
## `KernelBase<T>`
This is the core of the Automation Framework. It is an abstract class which takes a generic type of `IDataLayer`. `IDataLayer` provides a set of methods for storing the status of the jobs, requests, meta data, stages and stage results. It also provides the framework with a way of restarting at specific stages. `IDataLayer` makes it possible to link Automation Framework with a variety of data sources, whether it be an SQL database or MongoDb. When a class inherits from `KernelBase` a constructor, two abstract properties and one abstract method must be implemented.
```c#
    public class Kernel : KernelBase<DataLayer>
    {
        public Kernel(DataLayer dataLayer, ILogger logger = null) 
            : base(dataLayer, logger) { }

        public override string Version =>
            Assembly
            .GetEntryAssembly()
            .GetCustomAttribute<AssemblyFileVersionAttribute>()
            .Version;

        public override string Name => "Example";

        protected override IStageBuilder Configure() =>
            GetStageBuilder<AutomationFramework.Module>();
    }
```
### Constructor
Takes the data layer and an implementation of `ILogger` as arguments.
### Version
Provided to help keep track of the version of the automation. This way checks can be performed on the compatibility when restarting the stages of a job.
### Name
The name of the automation.
### Configure
This is where the automation is built. The `GetStageBuilder()` method should be called to get the root `StageBuilder` and this is also what should be returned by the method.
### Run
The `Run` method is how the automation process is started. It takes `IRunInfo` and `IMetaData` as arguments.
```c#
    var kernel = new Kernel(new DataLayer(), new Logger());
    var task = kernel.Run(RunInfo<int>.Empty, new MetaData());
    while (!task.IsCompleted)
    {
        if (CancellationRequest(out var path))
            kernel.Cancel(path);
        await Task.Delay(5000);
    }
```
### Cancel
Is used to cancel the automation. 
## `StagePath`
Is an immutable class which is how the structure of the automation is stored. Each stage has a `StagePath` which describes its position in the automation. For example the root stage of an automation is always `1`, if the root stage had three children they would be `1-1`, `1-2` and `1-3`.
## `RunInfo<T>`
Is an immutable class which describes how the automation should run and from where. There are four properties:
* `RunType` Type - Is an enum with the following values:
  * Standard - Creates a new job. The Path, JobId and RequestId are irrelevant
  * From - Runs the job matching the JobId from the supplied Path and any of the paths children
  * Single - Runs the job matching the JobId and only the supplied Path
  * Build - Creates a new job and only Builds the `StageBuilder`. The Path, JobId and RequestId are irrelevant
* `StagePath` Path - The path to run
* `T` JobId - The job to run
* `T` RequestId - The request Id. A request cannot be re-run
## `IMetaData`
This is an empty interface, the meta data provides a way of passing information into the automation from external sources. 
## `StageBuilder`
The `StageBuilder` assists in creating the stage structure, using these two methods:
### Configure
This is where the module gets configured. Takes a `Func` delegate as an argument which should return an instance of a class implementing `IModule`.
### Add
Is used to attach a child stage. Takes an `Action` delegate as an argument which is passed a child `StageBuilder`.
```c#
    GetStageBuilder<Module>()
        .Configure((b) => new Module(b))
        .Add<Module>((c) => c.Configure((c) => new Module(c)));
```
## `Module` / `Module<T>`
There is the standard `Module` class and the `Module<T>` class. `Module<T>` produces a result class which is passed to `IDataLayer` and can also be used when adding child stages, the standard `Module` class doesn't create a result. 
```c#
    public class ExampleModule : Module
    {
        public ExampleModule(IStageBuilder builder) 
            : base(builder) { }

        public override string Name { get; init; } = "Example Module";

        protected override async Task DoWork(CancellationToken token)
        {
            Log(LogLevels.Information, "Doing work...");
            await Task.CompletedTask;
        }
    }
```
When inheriting from `Module` the `DoWork()` method is where the logic should go. 
```c#
    private IStageBuilder CreateExampleModule(StageBuilder<Module> builder) =>
        builder.Configure((b) => new(b)
        {
            Name = "Example Module",
            Work = async (m, t) =>
            {
                m.Log(LogLevels.Information, "Doing work...");
                await Task.CompletedTask;
            }
        });
```
A 'Module' doesn't have to be inherited, it can also be called directly in the kernel by impllementing the `Work` `Func<IModule, CancallationToken, Task>` delegate or in the case of the `Module<T>` class the `Func<IModule, CancallationToken, Task<TResult>>` delegate.
### IsEnabled
If false the stage and its children will not run. Is set to true by default.
### MaxParallelChildren
If zero all child stages will run in parallel. If set to one the child stages will run one at a time. Anything above one and that will be the limit on how many children can run at one time. Is set to 1 by default.
### OnLog
Is an event that is invoked everytime `Log` method is called.
### OnBuild
Is an event that is called during the build method.
### OnCompletion
Is an event that is called once the `Run` method has completed. Is always called even if the module faults.
### OnCancellation
Is an event that is called during the cancellation.
### PreCancellation
Is an event that is called just before the cancellation of the stage is actioned. Be aware this is called from another context.
### CreateChildren
```c#
    GetStageBuilder<Module>()
        .Configure((b) => new Module(b)
        {
            CreateChildren = (b) =>
            {
                b.Add<Module>((c) => c.Configure((c) => new Module(c)));
            }
        });
```
Is passed the `StageBuilder` that created the stage. When children are built this way they will not be created until after the stage has completed. With `Module<T>` this makes it possible to consider the stage result when creating the children.
```c#
        GetStageBuilder<Module<Result>>()
            .Configure((b) => new Module<Result>(b)
            {
                Work = async (m, t) => await Task.FromResult<Result>(new() { IsGood = false }),
                CreateChildren = (b, r) =>
                {
                    if (r.IsGood)
                        b.Add<Module>((c) => c.Configure((c) => new Module(c)));
                }
            });
```