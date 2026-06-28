
communicate with each other using a set of definitions and protocols.

Protocols
1. Rest - standard http 
2. GraphQL 
3. RPC - internal server

REST - built around resources
GET/ - retrieve data
POST/ - create data
PUT/ - idempotent update/replace
PATCH - partial update
DELETE - remove data

Inputs
1. Path param (resouces working with)
2. Query param ( optional filters)
3. Request body

Responses 
1. Status code 
2. Response body 

Codes:
2xx - success
4xx- client error
5xx - server error


Graph QL - Runs over HTTP
N+1 problem - solved with batching, data loader.
Field level access 

RPC - calling methods over network 
no overhead of https. 
protobuff to communicate

Pagination - Used when tons of resources returned. High latency. 
1. Page based - specify which page
2. Cursor - (tons writes, so sequence changes)- last event id, limit


Security 

@auth:admin
POST /event 

JWT- header of the http request 
Session token - random token 












