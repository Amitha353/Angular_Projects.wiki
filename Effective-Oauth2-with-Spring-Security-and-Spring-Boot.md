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
