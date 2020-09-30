## Getting Started

You need to start out by setting up your development environment. Since NESS does not have a maven repository, you should install NESS in your local repository. This can be done by cloning and building from source.

In your project's pom.xml, add a dependency:

```xml
<dependency>
    <groupId>com.github.ness</groupId>
    <artifactId>ness</artifactId>
    <version>2.5.0-SNAPSHOT</version>
</dependency>
```

## Building from source

At first the dependency will not resolve because it has not been installed locally. The following command should be sufficient:

`git clone https://github.com/herobrine99dan/NESS-Reloaded.git && cd NESS-Reloaded && mvn clean install`

It is also possible to use [jitpack](https://jitpack.io/), but we do not endorse this tool and recommend the above command instead.

## API Usage

### Entry Point

`NESSApi` is the entry point to the API. An instance can be obtained like so:

```java
NESSApi nessApi = Bukkit.getServicesManager().load(NESSApi.class);
```

You may need to depend or soft-depend on NESS inside your plugin.yml to ensure your plugin loads after the NESSApi has been added to the services manager.

Now that you have an instance of NESSApi, the javadocs are pretty self-explanatory and explain most things. However, some basic use cases are explained here.

### Infraction triggers

You can listen to violations by implementing `InfractionTrigger`, then registering your trigger with `nessApi.getInfractionManager().addTrigger(trigger)`.

By default your trigger is synchronised to the main thread before being invoked, but this can be changed by overriding the `context()` method to return a specified `SynchronisationContext`.

### Events

PlayerFlagEvent - called when a player is flagged for a specific check, and may be cancelled. This event may run asynchronously, so ensure any listeners are thread safe.

### Example

An example may be found [here](https://github.com/herobrine99dan/NESS-Reloaded/blob/master/src/test/java/com/github/ness/api/example/NESSExample.java).

### A Note on Internals, and Past API Usage

Only classes inside `com.github.ness.api` are valid API. Anything outside of that is internal implementation and can be changed at any time without notice.

It used to be recommended, improperly, that API users should call `new NESSApiImpl(NESSAnticheat.getInstance())`. This is wrong, and was never the intended access point of the API.