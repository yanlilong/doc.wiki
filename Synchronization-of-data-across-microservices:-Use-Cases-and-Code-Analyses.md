1.Synchronization of data across microservices

There are three services:
* service a creates user and group into keycloak. 
* Service b is a keycloak server, in order to manage users and group permission and services Authentication
* Service c is alfresco content management service
* Service d is a ldap server to implement user Authentication in alfresco.
