# Authentication

## Basic Auth

HTTP browser method to provide username and password during requests. Requests contains a header field with: `Authorization: Basic <credentials>`

## JWT (JSON Web Token)

Open standard defines compact way to securely transmit info between parties in the form of a JSON object. Verifiable with by digital signature that can be defined with private/public key. Signature verifies identity and reveals any tampering. JWT is included in all requests after user has logged in.

* Encrypted tokens hide claims from others.
* Signed claims certify party holding it signed it

## JWT Anatomy  

### Header

Includes the type of token and signing algorithm

### Payload

These are the claims, statements about the entity and additional data. Types include registered, public, and private.

### Signature

Combination of Base64Url encoded header and payload, a secret, and algorithm specified in header.

## JWT Benefits

* Small size makes it passable in HTML and HTTP environments
* Most languages have JSON parsers
* Works easily across platforms







