---
title: "Microkernel Architecture"
description: "The microkernel architecture (also known as plugin architecture) pattern consists of two types of architecture components: a core system and plug-in modules."
---

At my workplace, Comunin, I did some research on implementing a plugin system for our product. I thought I'd share my findings here so that anyone exploring a similar approach could benefit from them.

The microkernel architecture (also known as plugin architecture) pattern consists of two types of architecture components: a core system and plug-in modules. Application logic is divided between independent plug-in modules and the basic core system.

### Core :

The core is the main application, while plugins contain additional features that are added to the main application. Each plugin normally contains one new functionality. The core keeps track of attached plugins through a plugin registry, which includes information like the plug-in name and the protocol for accessing it.

### Plugin :

Plugins can be added or removed from the core anytime. One plugin’s addition or removal from the core does not affect the other plugins. Plugins are beneficial, providing extensibility, flexibility, and isolation of application features and custom processing logic.

## Applications

The Microkernel architecture is well suited to the following types of applications.

- Applications that want to enable an easy extension of the main application by third-party developers, or that need to support the addition of new features later (for example, Wordpress has a large number of plugins that support additional features for building websites).
- Applications that deal with many different data types or formats, or need special configurations for different situations (IDE’s, for example).
- Applications that want to remain as small as possible while allowing for plug-ins to be added only for the users that need them (for example, Adobe Flash Player for web browsers).

## Benefits

Structuring an application as a well-designed host framework and a set of plug-ins gives you many benefits as an application developer:

- Implement and incorporate application features very quickly.
- Easy to isolate and solve problems Because plug-ins are separate modules with well-defined interfaces.
- Create custom versions of an application without source code modifications.
- If the app requires an update, we can update the specific plugin rather than the core system. The application can continue running during maintenance and only the plugin being worked on would be unavailable.
- Third parties can develop additional features without any effort on the part of the original application developer.
- Plug-in interfaces can be used to wrap legacy code.

End-users also benefit from using applications with a plug-in architecture:

- They can customise feature sets to particular workflows.
- They can disable unwanted features, potentially simplifying the application’s user interface, reducing memory footprint, and improving performance.
- Can trim down application server to only those features that are needed, removing expensive non-used features such as messaging that consume memory, CPU, and threads that slow down the app server

## Implementation

It is critical to decide how plug-in modules will be connected to the core system when implementing a Microkernel framework. Some of the most common methods are as follows:

- OSGi (open service gateway initiative)
- Messaging
- Web services
- Direct point-to-point binding (i.e., object instantiation)

The following are some common tools/frameworks that are used in JVM based modular applications.

[**PF4J**](https://pf4j.org)

PF4J is an open-source, lightweight (around 100KB) Java plugin framework with few dependencies and a high degree of extensibility. It can easily convert a monolithic Java application into a modular application using PF4J. In practice, PF4J is a microframework, with the goal of keeping the core simple but extensible.

Furthermore, PF4J provides plugin lifecycle methods such as start, stop, and delete. Lifecycle methods are generally useful for giving super admin users more control.

[**Spring Plugin**](https://github.com/spring-projects/spring-plugin)

Spring Plugin provides a more pragmatic approach to plugin development by providing the core flexibility of having plugin implementations extending a core system’s functionality but of course not delivering core OSGi features like dynamic class loading or runtime installation and deployment of plugins. Although Spring Plugin thus is not nearly as powerful as OSGi, it serves a poor man’s requirements to build a modular extensible application.

[**Service Loader**](https://docs.oracle.com/javase/6/docs/api/java/util/ServiceLoader.html)

The *java.util.ServiceLoader.load(Class<S> service)* method creates a new service loader for the given service type, using the current thread’s context class loader. Service providers can be installed in an implementation of the Java platform in the form of extensions, that is, jar files placed into any of the usual extension directories. Each jar file should implement the same interface, which can use to register the content of the jar file (similar to the start method of an OSGi bundle). In this manner, we can separate the application context for each jar file and only make it available on startup.

## Dealing with clients

When considering plugins, we should also consider how we will serve the web clients and mobile clients within this architecture.

### Web Clients

These are some common patterns I’ve identified by looking at some projects:

**Micro frontends**

Micro Frontend is a Microservice approach to front-end web development. The current trend is to build a powerful and feature-rich web application that resides on top of a Microservice architecture. There are many JS frameworks that support this architecture. Upon them, [Single-SPA](https://single-spa.js.org/) is widely used in many open-source projects such as OpenMRS.

**MVC**

UIs are served as part of the backend using this method. OpenMRS used Spring MVC before switching into micro frontends.

**Serving as a web service**

The packaged UI is served as a web service. The UI can be accessed from a specific path. Entgra uses this method to serve UIs.

## Mobile

I was unable to locate information on rich implementations. However, there is a concept known as the Micro app. A micro app is HTML-based, small in size and customer-oriented, built to perform, specific functionality with a simple user interface. Unlike a feature-rich mobile application, micro apps have limited functionality and let users interact, perform specific tasks and leave the app with maximum efficiency. A single container super app hosts a myriad of micro-apps.

## Open-source applications that use the architecture

Here’s a list of some open source applications that make use of the Microkernel Architecture, Most organisations have used this architecture to create a business model by developing proprietary modules.

<div class="table-scroll">
<table>
<thead><tr><th>Name</th><th>Type</th><th>Core language</th><th>Technology</th><th>Web UIs of modules</th><th>Mobile</th><th>Business model</th></tr></thead>
<tbody><tr><td>OpenMRS</td><td>Medical Recording System</td><td>Java (Spring)</td><td>Web services</td><td>Micro frontends with Single SPA (previous - SpringMVC)</td><td>Custom clients</td><td>Non-Profit</td></tr><tr><td>Odoo</td><td>ERP and CRM</td><td>Python</td><td>Direct point-to-point binding</td><td>HTML, JS (on top of their framework)</td><td>Custom clients</td><td>Proprietary modules, Module store</td></tr><tr><td>Wordpress</td><td>Content management system</td><td>PHP</td><td>Direct point-to-point binding</td><td>PHP, HTML, JS</td><td>Custom clients</td><td>org - non-profit</td></tr><tr><td>Automattic - Hosting</td><td></td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>Discourse</td><td>Discussion platform</td><td>Ruby</td><td>Direct point-to-point binding</td><td>JS</td><td>React native. (seems like a web view)</td><td>Hosting, Proprietary modules</td></tr><tr><td>Engra</td><td>IoT Platform,EMM</td><td>Java</td><td>OSGi</td><td>Web services (React apps bundled as .war files)</td><td>Custom clients</td><td>Proprietary modules, Support</td></tr><tr><td>Intelij</td><td>IDE</td><td>Java</td><td>Service Loader</td><td>N/A</td><td>N/A</td><td>Proprietary modules (i.e. Enterprise edition)</td></tr></tbody>
</table>
</div>

## Things to consider

Highly customisable plugins — plugins can be easily added or removed also the code of the plugins can be modified without affecting other plugins or the overall functioning of the core.

Less customisable core — any changes to the core might render all the plugins useless, hence it is important to have backwards compatibility in mind before making major changes to the core.

Reduce boilerplates — Should not bother with things like subclassing, complex APIs, plugin registration. Keeping it simple is vital so that it’s easy and not just possible to extend. This will let the plugin API be used more and will encourage end-users to write plugins. Not just plugin developers.

## Challenges

- It can be difficult to decide what belongs in the microkernel and what doesn’t
- The predefined API for connecting the plugins to the core application might not be a good fit for future plug-ins (developers may have to create adapters for third party plug-ins with different connection formats).
- Too many plugins can slow down the application.
- Even if a plugin works perfectly when tested alone, some bugs may appear only with certain combinations of plugins, making it hard to fully test an application.
- If we need a plug-in that does two things that work in close tandem, we might have to implement two plugins because each plugin should only do one thing. But then, we need to have the two plugins talk to each other, which defeats the purpose of the architecture (each plugin should function separately).
- Resistant to change: Hardware changes or software changes might create problems with some/all plugins, which would require a refactor of all plugin code.
- Testing can be slow: mock plugin runners are not always possible, so you might just have to run the plugin “for real”.
- Difficult to test the entire system: While testing individual plugins is easy, it is often unknown how multiple plugins installed together will affect the system, as large numbers of possible combinations may exist, making it impractical to test everyone.

Security issues:

Extensibility of any sort is cause for concern when it comes to security. Because plug-ins run their own code in our host application’s address space, there are essentially no theoretical limits on what they do with the application’s address space.

There are, however, a few things you can do to prevent accidental misuse or abuse of your plug-in architecture:

- Warn users about installing plug-ins from third parties and the side effects they may cause. What software is installed is really up to them, so be sure they know the implications.
- Limit direct access by plug-ins to the application code and data. We should not provide the plug-in with pointers to your application controller objects, application data, or other information that could be accidentally misused or intentionally abused.

We can’t do much more than warning users and not directly give sensitive application data to plug-ins because there’s no easy way to tell well-written, well-intentioned code from badly written or ill-intentioned code. By implementing a plug-in architecture, we are paving the way for our application to behave in unexpected ways, both positive and negative.
