## Author 

Tanvir Rahman Mazumder

Tanvir Hossain Sakif 

## Swagger Documentation

## Introduction
> What is Swagger?

Swagger is an open-source framework for designing, building, documenting, and consuming RESTful web services. It is a tool that helps you write and show API documentation. It allows the developer to describe API in a standard format. Swagger creates a webpage that shows your API. Other developers can read it and try the API right from that page. Swagger uses something called OpenAPI format, usually written in YAML or JSON. Swagger is widely adopted in the API ecosystem and helps streamline development, testing, and documentation.

> Basic Syntax

Swagger (OpenAPI) defines APIs using a structured format (YAML or JSON). Here's a basic structure in YAML:
```yaml
openapi: 3.0.0
info:
  title: Example API
  version: 1.0.0
paths:
  /users:
    get:
      summary: Get list of users
      responses:
        '200':
          description: A JSON array of user names
```

## Key Components and Keywords

* **openapi**: Specifies the OpenAPI version (e.g., 3.0.0).
* **info**: Metadata about the API (title, version, description).
* **paths**: Defines available endpoints (/users, /products, etc.).
* **components**: Reusable components like schemas or security definitions.
* **servers**: Lists the base URLs for the API.
* **tags**: Organize operations for better readability.

## Installation
>How to install swagger?
```bash
npm install swagger-ui-express swagger-jsdoc
```

## Usage
Tutorial video link->[click here](https://www.youtube.com/watch?v=S8kmHtQeflo&t=303s)
### Documenting APIs with Swagger
```js
/**
 * @swagger
 * /login:
 *   post:
 *     summary: Login user
 *     parameters:
 *       - in: body
 *         name: credentials
 *         schema:
 *           type: object
 *           properties:
 *             username:
 *               type: string
 *             password:
 *               type: string
 *     responses:
 *       200:
 *         description: Successful login
 */

```

>To visualize and serve Swagger documentation using Express:
```js
const express = require('express');
const swaggerUi = require('swagger-ui-express');
const swaggerJsdoc = require('swagger-jsdoc');

const app = express();

// Swagger config
const options = {
  definition: {
    openapi: '3.0.0',
    info: {
      title: 'My API',
      version: '1.0.0',
    },
  },
  apis: ['./routes/*.js'], // Where your Swagger comments will be
};

const specs = swaggerJsdoc(options);
app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(specs));

// Start server
app.listen(3000, () => console.log('Server running on http://localhost:3000'));

```

>Visit Your API Docs
```bash
http://localhost:3000/api-docs
```

>Here's a simple and clear example of how to document GET, POST, and DELETE API endpoints using Swagger (swagger-jsdoc) style comments.


**Example-1**
```js
/**
 * @swagger
 * /users:
 *   get:
 *     summary: Get all users
 *     description: Returns a list of all users
 *     responses:
 *       200:
 *         description: A list of users
 *         content:
 *           application/json:
 *             schema:
 *               type: array
 *               items:
 *                 $ref: '#/components/schemas/User'
 */
```
**Example-2**
```js
/**
 * @swagger
 * /users:
 *   post:
 *     summary: Create a new user
 *     requestBody:
 *       required: true
 *       content:
 *         application/json:
 *           schema:
 *             $ref: '#/components/schemas/UserInput'
 *     responses:
 *       201:
 *         description: User created
 */
```
**Example-3**
```js
/**
 * @swagger
 * /users/{id}:
 *   delete:
 *     summary: Delete a user
 *     description: Removes a user by their ID.
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema:
 *           type: integer
 *         description: The user ID
 *     responses:
 *       200:
 *         description: User deleted successfully
 *       404:
 *         description: User not found
 */
```
## Advantages

**Interactive Documentation:**

* Swagger UI provides a user-friendly, interactive interface to explore and test APIs. 
* Enhances developer understanding and speeds up testing and onboarding.

**Standardized Format (OpenAPI):**
*  Follows the OpenAPI Specification, ensuring consistent, interoperable documentation across tools.
* Helps maintain clarity and uniformity in API documentation across teams.

**Tooling Ecosystem:**

* Offers a rich set of tools (UI, Editor, Codegen, CLI).
* Supports end-to-end API development—from design to client SDK generation.

**Code Generation:**

* Swagger Codegen can generate server stubs and client libraries in multiple languages.
* Saves time and reduces boilerplate code.

**Language-Agnostic:**

* Can be used with any backend framework or language.

## Disadvantages

**Learning Curve for YAML/OpenAPI:**

* Requires understanding of YAML/JSON and OpenAPI syntax.
* Teams may need training or initial setup support.

**Manual Maintenance:**

* Can lead to outdated docs if not regularly reviewed alongside code changes.

**Overhead in Small Projects:**

* Simpler documentation methods may be more appropriate in such cases.

**Complexity in Advanced Use Cases:**

* Careful planning and possibly tooling support are needed.