Q1. Role of Frontend (FE)
Frontend is basically the part of a web application that users see and interact with directly in their browser.
For user interface, the frontend displays all the visual elements like buttons, forms, images, and text that make up the website layout. It uses HTML for structure, CSS for styling, and makes everything look good.
For user interaction, the frontend handles what happens when users click buttons, fill out forms, or scroll through pages. JavaScript makes the page respond to user actions without needing to reload.
For communication with backend, the frontend sends requests to the backend (like when you submit a form) and receives data back (like getting a list of products). It then displays this data to the user in a nice format.

Q2. Role of Backend (BE)
Backend is the behind-the-scenes part of a web application that users don't see directly. It runs on a server.
For server-side processing, the backend handles all the business logic and calculations. For example, when you log in, it checks if your password is correct, or when you buy something, it calculates the total price with taxes.
For database handling, the backend communicates with databases to store and retrieve data. It can save user information, fetch product details, update records, and delete old data when needed.
For security and authentication, the backend verifies user identities, manages login sessions, protects sensitive data, and makes sure only authorized users can access certain features. It validates all incoming data to prevent attacks.

Q3. Business Logic
Business logic is the set of rules and processes that define how a web application should work according to real-world business requirements.
Example 1 - E-commerce discount system: When a customer adds items to their cart, the business logic checks if they're eligible for discounts. If the cart total is above $100, apply a 10% discount. If they're a premium member, give an additional 5% off. The logic also ensures discounts don't stack in ways that aren't allowed.
Example 2 - Banking transaction: When transferring money between accounts, business logic checks if the sender has enough balance, validates the receiver's account exists, applies transaction fees, and ensures the transfer amount meets minimum/maximum limits. It also logs the transaction for record-keeping.
Example 3 - Course enrollment system: When a student tries to enroll in a course, the logic checks if they've completed prerequisite courses, if there are available seats, if the enrollment deadline hasn't passed, and if they haven't already enrolled. Only then does it allow enrollment.

Q4. Client-Server Model
The Client-Server Model is how computers communicate over a network where one computer (client) requests services and another computer (server) provides them.
Who is the client: The client is typically a user's device like a web browser, mobile app, or desktop application. It's the one making requests for information or services. For example, when you open a website in Chrome, your browser is the client.
Who is the server: The server is a powerful computer that stores data and runs applications. It waits for requests from clients and sends back responses. For example, when you visit Facebook, their servers send you the webpage data.
How communication happens between them: The client sends a request (like "show me this webpage" or "save this data") over the internet using protocols like HTTP. The server receives the request, processes it (maybe fetches data from a database), and sends back a response with the requested information. Then the client displays this information to the user

Q5. Three-Tier Architecture
Three-Tier Architecture divides a web application into three separate layers that work together but are kept independent.
1. Presentation Layer: This is the frontend/user interface that users interact with directly. It displays information and collects user input. Examples include web pages, mobile app screens, or desktop application windows. It focuses only on how things look and feel.
2. Application (Business) Layer: This is the middle layer that contains all the business logic and rules. It processes data received from the presentation layer, makes decisions, performs calculations, and coordinates between the presentation and data layers. This is where the actual application intelligence lives.
3. Data Layer: This layer manages data storage and retrieval. It includes the database and all the code that interacts with it. It handles saving data, fetching data, updating records, and ensuring data integrity.
Why this architecture is used: It makes applications easier to maintain because changes in one layer don't affect the others. Different teams can work on different layers simultaneously. It's also more secure because the database is separated from user-facing components. You can also scale each layer independently based on needs.

Q6. JavaScript as a Backend Language
JavaScript is used as a backend language mainly through Node.js, which allows JavaScript to run on servers instead of just in browsers.
Performance: Node.js uses an event-driven, non-blocking architecture which makes it really fast for handling multiple requests at once. It's especially good for applications that need to handle many simultaneous connections, like chat apps or streaming services. However, it's not the best choice for heavy computational tasks.
Ecosystem: JavaScript has npm (Node Package Manager) which is the largest package registry in the world. You can find libraries and tools for almost anything you need - from connecting to databases to handling authentication. This saves a lot of development time because you don't have to build everything from scratch.
Popular backend frameworks: Frameworks like Express.js, NestJS, and Fastify make backend development easier. Express is simple and flexible, NestJS is more structured and good for large applications, and Fastify focuses on speed. These frameworks provide tools for routing, middleware, and handling requests efficiently.
