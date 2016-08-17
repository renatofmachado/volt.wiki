# Routing

Volt uses routes to identify where requests are targeted, therefore every Volt server must have routes defined in order to be able to recognize requests. Routes are paths that lead into some action, meaning that whenever a request reaches your server, Volt will try to match the request path with the list of paths registered on the server. If a match is found, then the request is valid, and we execute the action defined for that route.

## Static Routes

Static routes are simple routes that always have the same value every time a request comes in. It just serves as a trigger to the server rather than to pass information.
To define a static route, you just have to normally write the name of the route, such as ```broadcast```.

For example:

```java
// Sent message "Hello Volt."

server.listen("hello", (request) -> {
    System.out.println(request.get("hello")); // null
}
```

## Dynamic Routes

Dynamic routes, unlike static routes, can have different values every time a request comes in. They allow you to retrieve specific information from the message at any time. Dynamic routes are defined by a ":" prefix. You will always be given a `List<String>` with the `get()` method, even if you only have one value. For example:

```java
// Sent message "Hello Volt."

server.listen(":hello", (request) -> {
    System.out.println(request.get("hello")); // Hello Volt.
}
```

## Route Looping

Route looping only works for the UDP protocol and with dyncamic routes. and allows you to easily handle your routes as multiple blocks. Since Volt tries to maximize the space usage of your UDP packets, it uses this concept to separate the multiple information you have in your message. For example, the route: `:name|:file` can receive multiple messages, such as:

`volt|icon.png` in which `volt` is associated with `:name` and `icon.png` with `:file`

But you can also provide even more data. For example:

`volt|icon.png|John Doe|avatar.jpeg` in which `volt` and `John Doe` are associated with `:name` and `icon.png` and `avatar.jpeg` with `:file`

Code example:

```java
// Sent message "volt|icon.png|John Doe|avatar.jpeg"

server.listen(":name|:file", (request) -> {
    System.out.println(request.get("name")); // ["volt", "John Doe"]
    System.out.println(request.get("file")); // ["icon.png", "avatar.jpeg"]
}
```

**Remember:** The `get()` method on the request will always provide you with a `List<String>`, even if it's empty.