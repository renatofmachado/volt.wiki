# Request

When a message is validated during the process of message validation upon arriving on the server, a `Request` object is also created, and it contains all of the details of the message as well as some additional information gathered by the server while processing the message. This object provides a easy and clean API to be used inside a connection.

# Requester

The `Requester` object contains information about who sent the request. This object provides a easy and clean API to access the requester data, and you are able to get this object from the `requester()` method inside the `Request` object.