Srping web client uses two type of web client implementation: Rest Template und WebClient.
## WebCleint
WebClient ist an interface of the Spring Web Reactive module, will be replaceing the classic RestTemplate.
The 
## RestTemplate

RestTemplate is one of the Spring's web client implementation.


### ClientHttpResponse
ClientHttpResponse must be closed. And any created resources must be freed.
e.g.if we tests response,  response will be closed by verify(response).
 
`verify(response).close();`