# E-commerce-api-testing
A Postman mini-project demonstrating API authentication, dynamic token extraction, and automated request chaining using DummyJSON.

📝 Overview
This repository contains a Postman mini-project demonstrating automated API testing, focusing on "Authentication", "Dynamic Token Extraction", and "Request Chaining". It simulates a real-world E-commerce backend testing scenario using the [DummyJSON API](https://dummyjson.com/).

Instead of manually copying and pasting tokens, this project uses Postman's pre-request and test scripts (JavaScript) to automate the entire authentication workflow.

 ✨ Key Features & Learning Outcomes
Environment Variables: Dynamic management of the `base_url` to easily switch between testing environments.
  JWT Authentication: Handling Bearer tokens for secure API endpoints.
  Dynamic Data Extraction: Using Postman test scripts to parse JSON responses and save specific data (like a login token or product ID) as global/environment variables.
  Request Chaining: Automatically passing data fetched from one API request into the headers or parameters of subsequent requests.

 🛠️ Tech Stack & Tools
API Testing: [Postman](https://www.postman.com/)
  Scripting: JavaScript (Postman Sandbox)
Mock API: [DummyJSON Ecommerce API](https://dummyjson.com/)

📂 Project Workflow
The collection executes the following sequence of requests:
1. **POST - User Login:** Sends credentials (`kminchelle`) to the `/auth/login` endpoint. A test script automatically captures the returned JWT and saves it as the `{{token}}` variable.
2. **GET - Fetch Current User:** Hits the secure `/auth/me` endpoint. The Authorization header dynamically inherits the `{{token}}` variable to authenticate the request.
3. **GET - Fetch All Products:** Retrieves a list of products from `/products`. A script captures a specific `id` from the list and saves it as `{{productId}}`.
4. **GET - Fetch Single Product:** Uses the dynamically saved `{{productId}}` to fetch the details of a specific item.

