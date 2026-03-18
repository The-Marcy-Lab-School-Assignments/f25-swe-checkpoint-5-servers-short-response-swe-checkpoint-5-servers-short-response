# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

A server is a computer that can store, manage and share resources over the internet. In the HTTP request-response cycle, the client sends a request with a method (GET, POST), endpoint(URL), headers and body. The server processes it and returns a response with a status code(for example: 200, 404), headers and a body. This is how data is exchanged between frontend and backend.


## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

A middleware is a function in Express that runs between receiving a request and sending a response. It is used for tasks like logging or authentication. Middleware does not usually send the final response unlike controllers. The `next()` function passes control to the next middleware. Without `next()`, the request will not continue.


## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

API keys should not be used in frontend code because users can easily access them, which can lead to misuse. A backend server solves this problem by acting as a proxy, where it makes API requests using the key and returns the data to the client. This keeps the key hidden from users. Environment variables (.env) are used to securely store API keys outside the main code. 


## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

First, check if the route `/api.bookmarks/:id` is correctly defined in the server. Second, confirm that the PATCH method is implemented for that route. Third, verify that the request URL and port in Postman are correct. Also, check if middleware is preventing the request from reaching the handler.
