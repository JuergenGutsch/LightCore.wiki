# Documentation for LightCore 1.0 - 1.5.1

The LightCore documentation contains an [Introduction](#), informations about [XML-Configuration](#) and a lot more.

## Index
* [Introduction](https://github.com/JuergenGutsch/LightCore/wiki/LightCore-1.0-to-1.5.1-Documentation#Introduction)
* more coming soon...

You will find additional informations under the following blogposts.

## Blogposts on LightCore 1.0 (German)
* [Jürgen Gutsch: DI / IoC mit LightCore](http://www.aspnetzone.de/blogs/juergengutsch/archive/2010/01/01/di-ioc-mit-lightcore.aspx)

## Article serie about LightCore 1.0 from Roberto Bez (German)
* [Einführung in LightCore](http://www.aspnetzone.de/blogs/robertobez/archive/2010/01/16/inversion-of-control-di-ioc-container-lightcore.aspx)
* [Registrierung über Xml Module](http://www.aspnetzone.de/blogs/robertobez/archive/2010/02/21/ioc-container-lightcore-registration-xml-module.aspx)
* [Registrierung von Generics](http://www.aspnetzone.de/blogs/robertobez/archive/2010/02/21/ioc-container-lightcore-registration-generics.aspx)

## Additional Resources
* [Topics on myCSharp.de with the search term "lightcore"](http://www.mycsharp.de/wbb2/search.php?searchstring=lightcore&boardids%5B%5D=*&send=send)
* [Topics on stackoverflow.com with the tag "lightcore""](http://stackoverflow.com/tags/lightcore)

## [Introduction](#introduction)

You will learn the basics of LightCore with this introduction.
For the advanced features, please choose on the right menu bar.

### Know the framework

Only one reference to **LightCore.dll** is needed.
Aside this, there are a few optional components:

**LightCore.dll**

* Core component, not optional

**LightCore.Configuration.dll**

* Optional, only needed if LightCore should be configured with xml

**LightCore.Integration.Web.dll**

* Optional integration for ASP.NET and ASP.NET MVC
 
**LightCore.CommonServiceLocator.dll**

* Optional adapter for LightCore to use with the CSL (Common Service Locator)

#### Additional files within the deployment of LightCore

**LightCore.xsd**

* Should be added to your solution or project. That gives you Intellisense for the LightCore Configuration in Visual Studio

**SampleConfiguration.xml**

* Examples for a LightCore Konfiguration, with .NET app- / web.config and without the .NETconfiguration api

### Simple Example

You can add registrations on the application startup with the **ContainerBuilder** class. If you call the **Build()** method on the ContainerBuilder, it will return an configured container. 
It is usual to hold the container once per application in the application scope (static):

For simple usage, you will register types and use the container to get instances.

See this simple example:
```csharp
var builder = new ContainerBuilder();
builder.Register<IFoo, Foo>();

IContainer container = builder.Build();
IFoo foo = container.Resolve<IFoo>();
```

You may use two generic type arguments, within the **Register()** method, the first represents the contract, and the second the implementation. After that, you can get an instance with by one **Resolve()** call.

### Registering Dependencies

As we’ve seen, the **Register()** method can be called with two generic type arguments. But there is another way to register dependencies. You can pass two **Type** instances to the **Register()** method. The two type arguments are used typically if you generate a Type on runtime.
```csharp
Type typeOfContract = typeof(IFoo);
Type typeOfImplementation = typeof(Foo);

builder.Register(typeOfContract, typeOfImplementation);
```

Another option is the use of delegates / lambda expressions for registerations. These are fast and flexible on resolution.
With the argument (in the code below c), it`s possible to take advance of the container to resolve inner dependencies. This way, you can build a huge object hierarchy only with delegates.
```csharp
builder.Register<IFoo>(c => new Foo());
builder.Register<IFoo>(c => new Foo(c.Resolve<IBar>()));
builder.Register<IFoo>(c => FooFactory.GetFoo());
```

Its also possible, to register dependencies over xml. See: [here](#).
If this is not enough, you can write your own implementation of a **RegistrationModule**. Such a implementation will contain registration-logic.