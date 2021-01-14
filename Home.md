# Automation Framework
Is a framework to assist in creating modular restartable code. 
## KernelBase
This is the entry point of the Automation Framework. It is an abstract class which takes a generic type of IDataLayer. IDataLayer provides a set of methods for storing the status of the jobs, requests, meta data, stages and stage results. It also provides the framework with a way of restarting at specific stages. IDataLayer makes it possible to link Automation Framework with a variety of data sources, whether it be an SQL database or MongoDb. When a class inherits from KernelBase a constructor, two abstract properties and one abstract method must be implemented.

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