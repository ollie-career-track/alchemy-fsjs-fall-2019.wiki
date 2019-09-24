# Express

## Middleware

Middleware are functions invoked by the Express routing layer before the final request handler. They have parameters for the request and response objects, and `next()`, a reference to the next middleware function.

### Functionality

* Execute code
* Change request & response objects
* End request-response cycle
* Call next middleware function

## Routing

Specifies how app endpoint URIs respond to client requests. Route paths define where requests can be made with the request method. Route Parameters are segments that capture values specified within the URL, an object with route names as keys.

