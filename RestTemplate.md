## RestTemplate

RestTemplate is one of the Spring's web client implementation.


### ClientHttpResponse
ClientHttpResponse must be closed. And any created resources must be freed.
e.g.if we tests response,  response will be closed by verify(response).
 
`verify(response).close();`