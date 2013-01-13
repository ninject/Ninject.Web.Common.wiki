**This chapeter explains a new feature comming with the next release. It is not supported by the current release.**

This chapter explains how to setup an application in case you want to host the web services yourself in you application instead of deploying the application to IIS.

The first step is to add a reference to Ninject.Web.Common.Selfhost either by adding the reference manually or install the corresponding NuGet Package.

The second step is to create and start a <code class="syntax brush-csharp">NinjectSelfHostBootstrapper</code> instance in cour composition root of your application like shown in the following example:

<pre class="syntax brush-csharp">
```text
private void StartNinjectSelfHost()
{
    var someServiceConfiguration = ...    // Configurations are specific to the type of
    var anotherServiceConfiguration = ... // web service. Please read the documentation for
                                                  // the technology you are using.
    this.selfHost = new NinjectSelfHostBootstrapper(
        CreateKernel, 
        someServiceConfiguration,
        anotherServiceConfiguration);
    this.selfHost.Start();
}

/// <summary>
/// Creates the kernel.
/// </summary>
/// <returns>the newly created kernel.</returns>
private static StandardKernel CreateKernel()
{
    var kernel = new StandardKernel();
    kernel.Load(Assembly.GetExecutingAssembly());
    return kernel;
}
```
</pre>