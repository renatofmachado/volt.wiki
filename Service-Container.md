# Services

Sometimes you may wish to use external services from your application inside your server connections. Each server has access to a service container which allow to register and resolve services. Every time you resolve a service you will get a fresh new instance of that service.

# Singleton Services

A Singleton Service is exactly like a normal service, but it only is resolved once. This can be seen in more detail down below.

# Registering Services

At any point in your application lifetime you can register a service inside your server. Although, the most common way to do it is to bootstrap your services where you start your server.

Imagine a User Interface object such as a `Button` which has the `submit()` method.

### Lambda Expression

You can easily register this object by doing:

```java
server.register("submitButton", container -> new ButtonInstance());
```

The instance of the container will be passed into your Service Provider lambda expression, and you must return an object.

### Service Provider

However, you can also set up a service without using a Lambda Expression. You can create a class that implements the `com.github.oxyzero.volt.support.ServiceProvider` interface and do this instead:

```java
class ButtonServiceProvider implements ServiceProvider<Button>
{
    @Override
    public Button apply(Container container) {
        return new ButtonInstance();
    }
}

server.register("submitButton", new ButtonServiceProvider());
```

### Singletons

In order to register a singleton you can simply add a `true` boolean on the `register()` method as the third argument.

```java
server.register("submitButton", new ButtonServiceProvider(), true);
```

# Resolving Services

You can resolve services by using the `resolve()` method.

```java
server.register("instance", c -> "hello " + (int) (Math.random() * 100));
server.register("singleton", c -> "hello " + (int) (Math.random() * 100), true);

// Instances
String i1 = (String) server.resolve("instance"); // hello 22
String i2 = (String) server.resolve("instance"); // hello 58

// Singletons
String s1 = (String) server.resolve("singleton"); // hello 89
String s2 = (String) server.resolve("singleton"); // hello 89
```