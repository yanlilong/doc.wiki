# OAuth 2.0
OAuth 2.0 defines an authorization layer and separating the role of the client(client) from  resource owner

OAuth 2.0 enables a third-party application to obtain limited to an HTTP service, either on behalf of a resource owner by orchestrating an approval interaction between the resource owner and the HTTP service, or by allowing the third-party application to obtain access on its own behalf.
open questions:
1. how can define limited resource?

## OAuth Roles
OAuth defines four roles:
* resource owner
* resource server
* client
* authorization server
The server issuing access tokens to the client after successfully authenticating the resource owner and obtaining authorization.
## OAuth 2.0 Protocol Flow
Protocol Flow is very import to understand Logic of this protocol.
1.Client send Authorization Request to resource owner
2.resource owner send **grant Authorization** to client
which grant type has this protocol?
3.client send this grant Authorization from resource owner to Authorization server
4.Authorization send access token to client
5.client send access token to resource server
6.resource server send protected resource to client 


## Authorization Grant
* authorization code
* implicit隐含的
* resource owner password credentials
* client credentials

**as well as an extensibility mechanism for defining additional types**

## HTTP Redirections
HTTP 302 state code, OAuth2 protocol extensions HTTP redirections

## OAuth use case Analyse
1.  GitLab as an OAuth2 provider
Gitlab support the following authorization flows:
* web application flow
request authorization code with the GET endpoint: 
(https://gitlab.example.com/oauth/authorize?client_id=APP_ID&redirect_uri=REDIRECT_URI&response_type=code&state=YOUR_UNIQUE_STATE_HASH&scope=REQUESTED_SCOPES)
* implicit grant flow
* resource owner password credentials flows

2. Spring-boot example
 