# HTTP & REST

## HTTP (Hypertext Transfer Protocol)

A stateless application layer for communication. HTTP forms the foundation of the modern web and provides network configuration between hosts and clients. Structures request/response pair for client requests and communication.

## REST API (Representational State Transfer)

Architectural style for designing network applications. An API that uses the client-server protocol HTTP. Treats server objects as resources that can be created/destroyed. Can be used by any programming language.

### HTTP Verbs

* GET: fetch resource
* POST: create new resource
* PUT: update existing resource
* DELETE: destroy resource
* HEAD: GET without message body
* OPTIONS: returns supported HTTP 

### Status Codes

* 100s: info messages
* 200s: tells client when request has been successfully processed 
* 300s: redirection
* 400s: client error (invalid/bad request)
* 500s: server error 