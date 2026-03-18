# Short Response Questions

Answer each of these questions completely but concisely. Use the proper technical terminology. You may refer to the [Marcy Lab School Docs](https://marcylabschool.gitbook.io/marcy-lab-school-docs) or Google but do NOT copy and paste definitions or explanations verbatim.

You can earn up to 6 points for each response (3 points for writing quality, 3 points for technical content).

Before submitting your responses, use a spell checker / AI to ensure that you have no grammar or spelling mistakes.

## Question 1: Servers and HTTP

What is a server? Describe the HTTP request-response cycle including the key components of a request (method, endpoint, headers, body) and a response (status code, headers, body). Use an analogy to support your explanation.

**Your Answer:**
A server is a program or computer that receives requests and responds accordingly. The HTTP request-response cycle consists of a client sending a request to the server, asking for the data. While the server sends back a response based on the request. The **request** consists of `methods, headers, an endpoint, and a body`. The methods include `GET`, `POST`, `PATCH`, and `DELETE`. `GET` allows the client to *retrieve* data, `POST` allows the client to *create* new data, `PATCH` allows the client to *update* existing data, and `DELETE` allows the client to *erase/extinguish* data. The endpoint is the address of the data you are trying to route to. Headers are the content-type. For example, if you want to display a message, you would use `'Content-Type': 'text/html'`. But if you would like to view the data itself, you would use `'Content-Type': 'application/json.'` `Body` is the data sent with the `methods`. A `response` contains `status code, headers, and body`. The headers are the same as previously said, but the `body` sends data back using JSON, HTML, etc. The `status code` is a number indicating a result. The list is really long, but in short, it lets the client know whether the server was able to handle the data appropriately.

**Example:** When ordering food online, you would send the order you have placed to the restaurant. The restaurant then sends back a receipt of your order to let you know your order was successfully placed. So in this case, we are sending a `POST` request that creates a new order. The header is the order type, a mobile/delivery order. And the body is the food items that are within the order. The restaurant responds with a confirmation that the order has successfully gone through(this is our status code). The body will then send a receipt back to the customer to confirm the contents of the order(the body).

## Question 2: Middleware

What is middleware in Express? How does it differ from a regular controller? Explain the role of `next()` and provide an example of when middleware is useful.

**Your Answer:**
Middleware in Express intercepts incoming requests before allowing the controller to run. It differs from a regular controller as it will check if the request even works to begin with, not allowing time to be wasted trying to run the request. The role of `next()` passes the request to the controller so it can do whatever it wants with it. 

**Example:** When going to the airport you would bring in your flight information and passport, handing it to the front desk. They would check if you exist and are ready to board the plane. They then allow you to board the flight and land at your destination with no problem. The request would be your passport, the middleware would be the front desk, and the controller would be the airplane. Before letting the pilot/ crew take responsibility for you, the front desk checks if you are even eligible to board the flight.

## Question 3: API Key Security

Why is it dangerous to use API keys in client-side (frontend) code? Explain how a backend server solves this problem (the "proxy" pattern). Include what role environment variables (`.env`) play in this approach.

**Your Answer:**
It is dangerous to use API keys in client-side(frontend) code because it can expose your API request resources, allowing malicious users to steal the request resources. A backend server solves this problem by storing the API in a `.env` file. This file is hidden to every user except the developer making the server.

## Question 4: Debugging a Server

A fellow student is building an Express server. They send a `PATCH` request to `/api/bookmarks/1` using Postman, but they receive a `404` status code. List at least three things you would check to debug this issue and explain why each one could be the cause of the problem.

**Your Answer:**
First: I will check if the endpoint `bookmarks` was even created to begin with. Since you are getting a `404`, this means the requested resource could not be found. Run a `GET` request to check the "bookmarks" and see if there is a resource called `bookmarks` that is holding data. And do another `GET` for `/api/bookmarks/1` to see if the resource is available. If not, then you just need to create a `bookmark` so an `ID` can be generated. 

Next: I would check if we are using the correct API key. Check for a `.env` file, as this can prevent malicious users from stealing and modifying the API key. Always make sure you are using a relative path in the `URL`, since we are now using `.env` to hold the API key. The relative path allows us to search the route of the endpoint instead of manually importing a full api query parameter. This allows for short and clean code.

Finally: Rewrite the function and make sure you are doing **order matters**. Something as simple as this does not look like it would change much, but JavaScript runs from one line to the other accordingly. 