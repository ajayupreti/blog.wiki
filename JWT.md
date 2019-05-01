![](https://cdn-images-1.medium.com/max/1200/1*3yU_Zbhj9zDZwboFLHS1rg.png)

We can summarise above picture into following points:

* A client sends username/password combination to the server
* The server validates the authentication
* If authentication is successful, the server creates a JWT token else establishes an error response
* On successful authentication, the client gets JWT token in the response body
* Client stores that token in local storage or session storage.
* From next time, the client for making any request supplies the JWT token in request headers like this. Authorization: Bearer <jwt_token>
* Server upon receiving the JWT validates it and sends the successful response else error.


You might be wondering ‘Everything is clear to me except how the server is generating JWT?’. JWT token creation is a vast and beautiful topic, and you get a whole lot of details here. https://jwt.io/introduction/

After reading that whole algorithm to generate tokens, you might be tempted to write your functionality. Hold on! There are many libraries available in different languages developed already. You plug them, and you get two main functionalities to generating JWT, validate JWT, etc.

Here I pick an NPM library called jsonwebtoken which is suggested by the JWT website rather than re-inventing the wheel.