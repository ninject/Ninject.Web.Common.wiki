#InRequestScope

For web applications you can use <code class="syntax brush-csharp">InRequestScope()</code> to have Ninject create a single instance for each request handled by your application.  For <code class="syntax brush-csharp">InRequestScope()</code> bound instances, Ninject will use <code class="syntax brush-csharp">HttpContext.Current</code> in case of HTTP applications and <code class="syntax brush-csharp">OperationContext.Current</code> in case of WCF requests as the scoping object.  Note that you do not have to use <code class="syntax brush-csharp">InRequestScope()</code> to use Ninject with your web application - you can use <code class="syntax brush-csharp">InTransientScope()</code> and even <code class="syntax brush-csharp">InSingletonScope()</code> if those behaviors are desired.  The main reason for using <code class="syntax brush-csharp">InRequestScope()</code> is to make sure that a single instance of an object is shared by all objects created via the Ninject kernel for that HTTP request (e.g. to share an object that is expensive to create).

**NOTE:** <code class="syntax brush-csharp">InRequestScope</code> is provided by an extension method. In order to use it you need to add the namespace <code class="syntax brush-csharp">Ninject.Web.Common</code> to your usings.

## Details regarding when, why and and how `Dispose` gets called in a Request Processing cycle

For detailed information about Scopes and Disposal, see read the [Object Scopes article in the Ninject core documentation](https://github.com/ninject/ninject/wiki/Object-Scopes).

The Ninject kernel maintains a weak reference to scoping objects and will automatically Dispose of objects associated with a scoping object when the weak reference to it is no longer valid.  Since <code class="syntax brush-csharp">InRequestScope()</code> uses <code class="syntax brush-csharp">HttpContext.Current</code> or <code class="syntax brush-csharp">OperationContext.Current</code> as the scoping object, any associated objects created will not be destroyed until <code class="syntax brush-csharp">HttpContext.Current</code> or <code class="syntax brush-csharp">OperationContext.Current</code> is destroyed. Since IIS/ASP.NET manages the lifecycle of these objects, disposal of your objects is tied to whenever IIS/.NET decides to destroy them and that may not be predictable.

To get more deterministic behavior, you can do any of the following:

1. Use the <code class="syntax brush-csharp">Ninject.Web.MVC*</code> packages to generate code to register the <code class="syntax brush-csharp">OnePerRequestModule</code> for you, i.e., the following code fragment in `NinjectWebCommon.cs`:
<code class="syntax brush-csharp">DynamicModuleUtility.RegisterModule(typeof(OnePerRequestHttpModule)))</code>
1. Register the <code class="syntax brush-csharp">OnePerRequestModule</code> with IIS/ASP.NET (see below for more detail)
1. Create your Kernel and Dispose it for each request (this is not recommended)

## Manually registering OnePerRequestModule in web.config (e.g. if you're not using a `Ninject.Web.MVC*` NuGet Package)

<code class="syntax brush-csharp">OnePerRequestModule</code> is an <code class="syntax brush-csharp">IHttpModule</code> provided by Ninject that will hook the <code class="syntax brush-csharp">EndRequest</code> callback and `Dispose` instances associated with <code class="syntax brush-csharp">HttpContext.Current</code> as part of the Ninject Kernel's Deactivation of tracked instances for you. You can register it using the following XML in your Web.Config:

<pre class="syntax brush-xml">
&lt;configuration&gt;
  &lt;system.web&gt;
    &lt;httpModules&gt;
      &lt;add name="OnePerRequestModule" type="Ninject.OnePerRequestModule"/&gt;
    &lt;/httpModules&gt;
  &lt;/system.web&gt;
&lt;/configuration&gt;
</pre>