# Injecting IHttpModules

Ninject.Web.Common lets you inject IHttpModules very easily. The only thing you have to do is to add a binding for your http module like this:

<pre class="syntax brush-csharp">
kernel.Bind&lt;IHttpModule&gt;().To&lt;MyHttpModule&gt;();
</pre>

If you are deriving from NinjectHttpApplication you have to add the NinjectHttpModule to your web.config.

<pre class="syntax brush-xml">
&lt;configuration&gt;
  &lt;system.web&gt;
    &lt;httpModules&gt;
      &lt;add name="NinjectHttpModule" type="Ninject.Web.Common.NinjectHttpModule"/&gt;
    &lt;/httpModules&gt;
  &lt;/system.web&gt;
&lt;/configuration&gt;
</pre>