# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:** 
A Server is a hardware that handles different services  requested from a Client(receives and responds). It also is a hardware that acts as a database that stores and handles data through a network. The HTTP request works like creating an order on amazon:

1. Client requests some specific information from the network(HTTP Request)(You Place an order for specifically waterproof Uno Cards to be delivered directly to your house)
2. Server takes in that request and searches the server using that request made from Client using networks( You await for your confirmation email to prove that your order Request went through)
3. The Server returns back some status code and headers to form the correct response to send back to the Client.(HTTP Response) (Your order is processed and the amazon workers place your waterproof Uno Cards into a box and send it back to the address you originally assigned the order to)

4. Client receives that response and utilizes that response like status code and headers to then create the body. (You receive your waterproof Uno Cards and take them into the pool and see if they are actually useful for when in water)


## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**

Middleware is the processes in between the requests and responses. It has the ability to change things in the request object and the response object. This is different from the regular controller because the regular controller is strictly in control of the ending response back to one specific routing, while Middleware can be wired to many different routes. The Middleware creates the teams for a basketball tournament, while the regular controller allows the teams to play and crowns a champion for each individual game. The role  of `next()` is to either continue onto the next function in the request or to stop adding onto the request and just send the request. `next()` handles the request chain and when it starts, stops or skips.


## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**

It is dangerous to use API keys in the client-side(frontend) code because API keys are personalized, and holds specific information relating to your personal information like cards paying for that API or even personal information. So in theory it is as if you posted your credit-card information on your instagram where anyone that has you added or comes up on your public page could utilize that to their greed or maliciously. The Backend server solves this issue using the "proxy" pattern which your frontend calls on your backend, then the backend calls on the proxy which directs to your API key then returns the response to the proxy then to your backend and back into the frontend. (env.)environment variable plays a huge part in this process because it is a variable that is essentially privated in the backend of your code and storing the API key, and to private it you would need to use `gitignore` so that it stores this privately in the .env variable and does not get uploaded to Github when your deploy your page.


## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**

1. Check the spelling of the API path is a great way to start your debug when you receive a 404. If anything is misspelled inside of your response request it will either give you an error or not load response, this is why we use curl to avoid mistakes alike this one.

2. Check which CRUD method `GET`,`POST`,`PATCH/PUT`, or `DELETE` is being used to make sure that its being routed correctly based off the original CRUD method use in the code. If incorrectly routed, the wrong method will be used and the request will not match the route handler.

3. Check the terminal routing logs to see if the requests are being sent and received from the correct ports. if running on the incorrect port nothing will show up and seem like there is a issue with your code but its just the server not matching up correctly.
