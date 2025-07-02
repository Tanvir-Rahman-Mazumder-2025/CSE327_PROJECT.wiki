# BoiBazaar – An Online Bookstore
## Prepared by:
  * Tanvir Rahman Mazumder 2232401642
  * Rezuan Islam Samir 2021092642
  * Tanvir Hossain Sakif 2232935642
  * Sajidul Abedin 2131586642
## Chapter 1: Introduction
### 1.1 **Purpose**


This document outlines the software requirements for the BoiBazaar. The system aims to offer a smooth, interactive platform for users to browse, search,        and purchase books online. It also provides administrative control for inventory management, order tracking, and user account handling. This document provides the foundation for designing, developing, testing, and maintaining the application. This document covers the full aspect of the whole project, not specific parts only.

### 1.2 Intended Audience
* 	Developers: To understand what features to build and implement.
* 	Testers: To create appropriate test plans and verify correct behavior.
* 	Project Managers (PMs): Supervising the development process
* 	Marketing Team: responsible for promoting the product.
* 	End-users (customers): interacting with the e-commerce platform.
* 	Administrator: responsible for managing the system.
### 1.3 Intended Use
In this section, we will discuss how each group can use the SRS for better understanding and role-specific application.
### 1.3.1 Administrators
They will use the SRS to understand the system requirements, deployment environment, and administrative responsibilities involved in managing and maintaining the Online Bookstore System.
### 1.3.2 Project Managers (PMs)
Project managers will use this document to plan and manage the project. It helps them know what the users need, what features to build, and how to keep everything on track.
### 1.3.3 Developers 
Developers will use this document to build the system. It tells them what to make, how it should work, and what rules to follow.
### 1.3.4 Testers
Testers will use this document to write test cases and make sure everything works as planned.
### 1.4 Product Scope
The BoiBazaar web application is an e-commerce-based online shop where user(customers) can buy their desired books from anywhere.
### 1.4.1 Benefits and Objectives
* 	Enhance accessibility to books without physical presence.
* 	Provide a digital platform for authors, publishers, and readers.
* 	Allow customers to pay quickly and safely.
* 	Let customers check the status of their orders and delivery updates.
* 	Encourage people to read more by offering good books and easy access.

### 1.5 Risk Definitions:
*  System Crash – Website may stop working during high traffic.
*  Security Breach – Hackers may access user info or payment data.
*  Inventory Error – Shows a book as available when it’s not.
*  Payment Failure – Online payment may not process correctly.

## Chapter 2: Overall Description
### 2.1 User Classes and Characteristics:
* 	Customer – Search books, Orders, Payments, Reviews
* 	Admin – Manages books, Users, and Inventory
* 	Buyer (Parent, Institutions) – Buy books for others
* 	Publisher – Uploads books, manages stocks

### 2.2 User Needs
The primary users of the bookstore management system are customers, store staff, and administrators. Each user group has specific needs that must be addressed to ensure a smooth and efficient user experience.
### 2.2.1 Customers need:
* 	An intuitive interface to browse books by genre, author, or keyword.
* 	Quick search functionality with filters and sorting options.
* 	Easy-to-use cart and checkout system with multiple payment options (e.g., card, mobile payment, cash on delivery).
* 	User account creation for order tracking and purchase history.
* 	Book ratings and reviews to guide their purchasing decisions.

### 2.2.2 Store Staff Need
* 	A secure login system to manage inventory and update book listings.
* 	Real-time stock tracking to prevent overselling.
* 	Tools for processing orders, issuing refunds, and handling customer service requests.
* 	A dashboard to view sales performance and customer feedback.

### 2.2.3 Administrators need
* 	Full control over user roles and permissions.
* 	Access to sales reports, inventory updates, and system analytics.
* 	Ability to manage promotional offers, discounts, and featured book listings.
* 	A content management system to update homepage banners or announcements.

Meeting these user needs will ensure that the bookstore platform serves its purpose effectively and delivers a seamless experience to all users involved.
### 2.3 Operating Environment
The bookstore system will operate in a web-based environment and may include optional mobile support in future versions. The system will be built using modern web development technologies and designed for compatibility across devices and platforms.
### 2.3.1 Hardware Requirements
* 	Client-side: Any device with a modern web browser (e.g. desktop, laptop, tablet, or smartphone).
* 	Server-side: Cloud-based or on-premise server with adequate RAM, storage, and processor capabilities to handle concurrent users and data processing.

### 2.3.2 Software Requirements
* 	Operating System (Server): Linux or Windows Server.
* 	Web Browser (Client): Chrome, Firefox, Safari, Edge (latest versions recommended)
* 	Backend Stack: Node.js / Django / Laravel (based on team’s final choice).
* 	Database: MySQL / PostgreSQL / MongoDB.
* 	Frontend: HTML, CSS, JavaScript (with frameworks such as React or Vue.js).

### 2.3.3 Network Requirements
* 	Stable internet connection for real-time data transfer between users and the server.
* 	Secure connection using HTTPS protocol.
The system will be designed to work efficiently in both low and high-bandwidth environments and will prioritize responsiveness and user accessibility.
### 2.4 Constraints 
### 2.4.1 Technical Constraints
* 	The system must be developed using open-source technologies (e.g. JavaScript).
* 	The bookstore will use responsive web design to support access across all desktop browsers.
* 	The system must be integrated with a secure payment gateway (e.g. bKash API).

### 2.4.2 Time Constraints
* 	The entire system, including testing and documentation, must be delivered within the academic semester timeline.
* 	Development phases for features are set to finish within decided deadlines within the team.

### 2.4.3 Budget Constraints
* 	Hosting and domain costs must be kept within a limited student budget.
* 	Usage of only free or open-source frameworks and libraries unless otherwise approved.
### 2.4.4 Regulatory and Compliance Constraints
* 	The bookstore must comply with general data security standards.
* 	All transaction data must be securely stored and encrypted.
* 	No copyrighted content (e.g. pirated books) may be uploaded or sold.

### 2.4.5 Resource Constraints
* 	The development team consists of students with enough knowledge required to build this project.
### 2.5 Assumptions 
* 	When using the service, users will possess a stable internet connection and a modern web browser. 
* 	Admin should be technically able to operate the dashboard which will be used to keep track of inventory and order processing.
* 	The customers will use legitimate identities to create accounts and offer honest data during the payment process. 
* 	The admins will manually enter or upload all books information (titles, prices, descriptions) and be considered accurate.
* 	It is assumed that books listed for sale do not violate intellectual property laws.

## Chapter 3: Requirements 

### 3.1 Functional Requirements

### 3.1.1 Register (User/Admin Account Creation)
As a user (Customer or Admin),
I want to register on the website by providing my basic details like username, email, password, address,
So that I can create my account and access the system.

**Success:**

* After the user submits the registration form (name, email, password, phone, address):
  * The system checks if the email is already used.
  * If not used, a message is shown: “User account successfully created.”
  * The user is redirected to the login page.

**Failure:**

* If the email is already registered:
  * A message is shown: “This email is already registered. Please log in.” Redirect to login page.
* If required fields are missing or invalid:
  * An error message is shown: “Please fill in all required fields correctly.”

### 3.1.2 User Authentication (Login)
As a registered user (Customer or Admin),
I want to log in securely with my email and password,
So that I can access the system based on my role.

**Success:**

* If login credentials are correct:
  * A customer is redirected to the homepage.
  * An admin is redirected to the admin dashboard.
  * A session cookie is created and stored in the user's browser to maintain the login state.

**Failure:**

* If email or password is incorrect:
  * A message is shown: “Invalid email or password”.
* If any field is empty:
  * A message is shown: “Please enter both email and password.”
### 3.1.3 Search Book
As a user (Customer),
I want to search for books using keywords like title, author, or category,
So that I can quickly find the book I want to buy.

**Success:**

* If the user types a search term (e.g., book title or author), the system:
  * Shows a list of matching books with name, price, and image.
  * Supports partial matches.

**Failure:**

* If no books match:
  * Show message: “No books found.”
* If search input is empty:
  * Show message: “Please enter a search keyword.”

### 3.1.4 Add a Book

As an admin, I want to add books, so that users can see and buy them easily. Admin can input title, author, price, and stock. System saves and shows success message.
### 3.1.4 Update a Book 

As an admin, I can update book info if there is anything wrong about the book, so that details stay correct. Admin can edit book fields. System updates and shows success message.
### 3.1.5 Delete a Book

As an admin, I can delete books, so that only available books will be shown in the system.  Admin can select a book to delete. System confirms and removes the book.
### 3.1.6 Add to Cart
As a customer,
I want to add selected books to my cart,
So that I can easily manage multiple items before proceeding to checkout.

Acceptance Criteria:

**Scenario:** Adding a Book to the Cart
* 	Given the user is logged in and browsing books,
* 	When the user clicks "Add to Cart" on a specific book,
* 	Then the system adds the book to the user's cart and displays a confirmation message.
**Scenario:** Viewing Cart Contents
* 	Given the user has added books to their cart,
* 	When the user clicks on the "Cart" icon,
* 	Then the system displays a list of all added books with quantity, price, and total cost.
**Scenario:** Updating Cart Items
* 	Given the user has books in the cart,
* 	When the user changes the quantity or removes an item,
* 	Then the system updates the cart and recalculates the total price in real-time.

**Success Criteria:**
* Item appears in the cart with correct title, quantity, and price.
* Cart can be updated or cleared
* System shows confirmation after every cart action.

**Failure Criteria:**
* 	If the user is not logged in, system redirects them to the login page.
* 	If the book is out of stock, show error message: “This book is currently unavailable.”
* 	If there's a server issue, display: “Could not add to cart. Try again later.”





### 3.1.7 Sort Books by Date/Price
As a customer,
I want to sort the list of books by publish date or price,
So that I can easily find the newest releases or most affordable options.

Acceptance Criteria:

**Scenario:** Sorting by Price
* 	Given the user is on the book listing page,
* 	When the user selects "Sort by Price (Low to High)" or "Price (High to Low)",
* 	Then the system updates the book list accordingly.

**Scenario:** Sorting by Date
* 	Given the user is browsing all available books,
* 	When the user selects "Sort by Newest First" or "Oldest First",
* 	Then the system displays books in correct chronological order of their publish dates.


### 3.1.8 Place Order
As a user (Customer),
 I want to place an order for selected books from my cart,
 So that I can purchase and receive the books at my given address.

**Success**

 When the user clicks "Place Order":
*   The system verifies user login and shipping/payment details.
*   Generates an order ID and confirms the order.
*   Displays: “Your order has been placed successfully.”
*   Adds the order to user's history.

**Failure**

* If user is not logged in:
  * Show message: “Please log in to place an order.”
* If cart is empty:
  * Show message: “Your cart is empty.”
* If shipping or payment info is missing:
  * Show message: “Please complete all required information.”

### 3.1.9 Add to Favourite
As a user (Customer),
 I want to add books to my favourites list,
 So that I can view or buy them later.

**Success**

* When user clicks "Add to Favourite":
  * Book is saved to user’s favourites list.
  * Show message: “Book added to your favourites.”

**Failure**

* If user is not logged in:
  * Show message: “Please log in to add books to favourites.”
* If book already exists in favourites:
  * Show message: “This book is already in your favourites.”


## 3.2 Non-Functional Requirements

### 3.2.1 Performance Requirements
Response Time: The system should respond faster to ensure a responsive user experience.
System Performance: The system should load pages (including search, book details, and cart) within 3 seconds under normal network conditions.

### 3.2.2 Safety Requirements
User Data Protection: The system should keep all user information safe and private. It must stop others from seeing or changing someone’s data without permission.
### 3.2.3 Security Requirements
Data Encryption: All important user information, like personal details and order details, should be encrypted while being sent or saved, so no one else can see or steal it.
### 3.2.4 Software Quality Attributes
Usability: The website should be simple and easy to use, and provide an interactive web interface.
Compatibility: The platform must work properly across all major browsers (Chrome, Firefox, Safari, Edge) and devices (PCs, tablets, smartphones).

### 3.2.5 Business Rules
Purchase Eligibility: Only registered users with a valid account can buy books from the website.




