# API Server

## Mongoose Middleware

Includes pre and post hooks, functions given control during async function executions. Specified on schema level. `Pre` middleware functions execute one after another with `next` while `Post` middleware functions execute after hooked method and all `pre` middleware have completed.

### Middleware Types

* Document 
* Model
* Aggregate
* Query

### Use Cases

* Complex validation
* Removing dependent docs
* Async defaults
* Async tasks triggered by action

## `router.param(name, callback)`

Adds callback triggers to route parameters. Includes the `name` of the parameter and `callback` as the callback function. Callback parameters: request, reponse, next, parameter value, and parameter name.

`router.param('user', function(req, res, next, id)) ...`

## Mongoose Subdocuments & Populate Virtuals

Subdocuments are documents embedded in other documents. Mongoose subdocuments allow for nesting schemas within schemas. They are stored in arrays or as nested subdocuments. They are saved when their top-level parent is saved. Mongoose virtuals define relationships between documents. 