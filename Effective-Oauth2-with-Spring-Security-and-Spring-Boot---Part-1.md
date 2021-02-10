### Spring Security Oauth2: the New Direction

#### The challenges with Authentication / Authorization in modern applications
##### The conventional approach with Spring Security
-> A login page prompting the user for their credentials, by default username and password.
-> This is then submitted to the server in the body of the request or in the header using HTTPS.
-> Server side the password hash is retrieved from the database and matched against the hash of the password in the authentication request.
-> If successful, a session is created with the authenticated user, and the cookie with the session ID is returned to the client.
-> All subsequent requests to the server include the session id to avoid having to re-authenticate.
-> Challenges with this approach:
1. The users credentials are handled by the application and transmitted in plain text, hence increased risk of being leaked.
2. Storing credentials alongside application data exposes them to any injection vulnerabilities.
3. It does not scale well, as the number of applications and services in the organization grows, each application might need a personal duplicated authentication and identity management. Often using different technology stacks requiring maintenance on all the login registration pages and keeping up to date with security best practices and updates becomes difficult.
----------------------------------------------------------------------------------------
### Why Tokens?

* Consider a web applications with numerous microservices.
- You could secure the communication between the browser and the web server or edge service and leave the internal services behind the firewall unsecure.
- It is exposed to malicious users who break into your network or internal malicious users.

* A popular Security Approach
 - A popular approach is basic authentication: Base64 encoder string of username:password, which is added to the header of the request with the authorization property.
- This would be passed down with each request and each endpoint would authenticate the username and password with a identity provider.
- This approach does not scale.
 - Each hop requires a call to the identity provider to authenticate the credentials and retrieve the identity details.
 - To many services are handling credentials increases the chances of them being leaked.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/basic_auth.PNG)

* Improvement
- After authentication with credentials is performed with the identity provider, an identifier like a GUID, is returned.
- This identifier can be sent instead. The identifier is a pointer in the identity server.
- It can then be passed around to other services. The services can verify and source the identity details from the provider.
- This solves the password problem as it is no longer handled by the services.
- This is essentially a token.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/token_authentication.PNG)
- However in the current form it is no different from a password, if a token leaks it could be used to access any information.
- It can be worse than a password since the user cannot simply change it.
- It also does not solve the scaling problem due to the identity checks at each hop.
- Hence tokens have an expiry time associated with them, to limit damage if exposed.
-> These token are referred to as (Opaque tokens by Reference).
 * It is a reference to the resource
-> Another type is By Value Token
 * It includes the state information within - username, email, bearer of the token is authorized for, hence eliminating the need to call the identity provider.
 * Hence, services can use the public keys of the provider to ensure it is valid.
 * These tokens are generally signed by the provider.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/tokenTypes.PNG)
* By value is preferred as it saves you the hop to the identity provider.
* However anyone who had access to the token has the visibility of the contents. In certain circumstances, data could be confidential and might give information about the types of roles authorized in the application.
* This can be solved by encryption or the use of opaque tokens.

###### Evolution Of Security Token
* Need a standard way to communicate tokens
* 1990's -> Kerberous Protocol specific.
* 2002's -> SAML protocol specific. (XML)
* 2015 -> JSON protocol Agnostic.
-> JSON Web Tokens (JWTs)
 - Light Weight - JSON map of information
 - Verifiable : Digitally signed and Base 64 URL encoded
 - Protocol Agnostic - Can be used standalone.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/JWT_opaque.PNG)
 
-> JWT
- JSON is a Bade64 URL-encoded, it so that it can be transmitted easily in the header, even in the URL.
- Although the payload is large, it can exceed the maximum length of the URL or header. 
- The message is split into 3 parts:
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/JWT_fields.PNG)
- JWT can be thought of as a signed cookie.
- With a JWT a mobile user can authenticate with an identity provider.
- The identity provider will gather the user information and permissions into a JSON map, sign it, create a JWT, and send it to the client.
- Now rather than the state being on the server it is on the client side.
- The client then includes it in every request that they make.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/JWT_transmit.PNG)
- The server is stateless and does not maintain and lookup state scales really well.

* JWT is a collection of standards - It is a standard token format.
- Hence we need standards like OAuth2 to define how to delegate access or which identity fields are require for federated access such as OpenID connect.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/JWT_stack.PNG)
----------------------------------------------------------------------------
#### Oauth2
- An open standard used to protect a resource known as the protected resource.
- Understand the actors involved in OAuth (Railway Analogy)
* A passenger wants to ride a train from Stop A to Stop B.
-> In OAuth the passenger is the `client` - the entity that wants access to the protected resource. 
- the train trip is the `protected resource`.
- The train trip is protected by the train station.
- In order for the passenger to get on the train, they need to get through the gates. 
-> In OAuth, the train station would be known as the `resource server`.
* Resource Server - An entity capable of authorizing access to the protected resource.
-> In order to get through the gates the passenger needs valid tickets.
* In OAuth, that would be known as the token -> It can be by value where the details are visible on the ticket, or like an eticket where the details of the trip are stored on the server and need to be looked up to validate.
*In order to get a valid ticket the passenger needs to use a ticket machine. The ticket Machine is the Authorization server, the entity responsible to issue tokens. However, before it can issue a token, it must check with the train company on the price and if they authorize access to the trip.
* The train company is the resource owner. Resource owner -> an entity capable of authorizing access to a protected resource.
####### Roles in Oauth 2
1. Client-> Entity that wants access to a protected resource. [User/Passenger]
2. Protected Resource -> Access the application [Train Trip]
3. Resource Server -> An entity capable of authorizing access to the protected resource. [Train Station]
4. Authorization Server -> Entity Responsible to issue tokens. [Ticket Machine]
5. Resource Owner -> An entity capable of authorizing access to a protected resource. [A Train Company]
6. Token -> Identification entity to progress with the authentication. [Ticket/eTicket]
--------------------------------------------------------------------------
#### Authorization Code Grant
*Victoria - The resource owner want to encrypt her holdings with the Client app (Crypto Portfolio)
* Crypto-portfolio and Facebook have a trust relationship. Crypto Portfolio is a registered client with Facebook and has unique client id and client key.
* Hence Victoria can authorize Crypto Portfolio to perform actions on her facebook account on her behalf, such as access her profile data, post on her wall, or access her friends list, etc.
1. Crypto-portfolio will display the option - login with facebook.
2. If Victoria clicks it, then crypto-portfolio will send a redirect request to Facebook's authorization server via her browser.
3. First, facebook will need to authenticate Victoria, she needs to sign in. Once authenticated. Facebook using the clientId and scope sees that the client "Crypto Portfolio" wants to access her profile and email.
4. This point Facebook will ask Victoria for her consent.
5. If Victoria agrees, Facebook will then send a redirect response to the client via the browser with the URI specified by Crypto portfolio.
6. The authorization code can then be used by the client in exchange for the access token.
- The authorization code is a random number and sender constraint token.
- Access tokens have a very short expiry time.
- Access token circulation is not safe especially via the browser.
- As access token are bearer tokens they have a very short expiry time. 
- A refresh token can be used by the client to give a new access token.
- Refresh tokens need to be stored securely on the client. If they are leaked they can be used by a malicious party to keep re-requesting access tokens. Hence they need to have expiry date and single use.
- Each time an access token is retrieved a new refresh token is issued as well.
![](https://github.com/Amitha353/Angular_Projects/blob/main/Spring-Oauth2/images/Oauth2.PNG) 
------------------------------------------------------------------
##### Oauth is "Delegated Authorization" and not "Authorization"
-> It is a resource owner giving a third party access to a protected resource on their behalf.
