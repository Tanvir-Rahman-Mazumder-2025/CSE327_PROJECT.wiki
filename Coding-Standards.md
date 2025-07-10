Coding Standards
1. Consistency
•	Maintain consistent coding style across the entire project.
•	Use uniform naming conventions, indentation, and formatting throughout all files to enhance readability and maintainability.
________________________________________
2. Naming Conventions
2.1 Variables
•	Use snake case for variable names.
•	Variables should be descriptive and indicate their purpose.
Examples:
 
2.2 Constants
•	Constants must use UPPERCASE_SNAKE_CASE and be defined at the module level.
Examples:
 
2.3 Functions
•	Use snake_case for all function names.
•	Name functions clearly based on their behavior.
Examples:
 


2.4 Classes
•	Use CamelCase with the first letter capitalized.
•	Class names must represent what the class is doing or managing.
Examples:
 
2.5 Packages and Modules
•	Use short, lowercase names for packages and modules.
•	Avoid underscores in package names for OS compatibility.
Example:
 ________________________________________
3. Comments and Documentation
•	Use docstrings for all modules, functions, and classes.
•	Use inline comments for complex logic or important notes.
Example:
 ________________________________________
4. Formatting and Indentation
•	Use 4 spaces per indentation level.
•	Limit lines to 79 characters maximum for readability.
________________________________________
5. Error Handling
•	Handle exceptions using try-except blocks.
•	Catch specific exceptions before general ones.


Example:
 ________________________________________
6. Import Formatting
•	Use separate lines for each import.
•	Order:
o	Standard libraries
o	Third-party libraries
o	Local modules
Example:
 ________________________________________
7. URL Formatting (if applicable for APIs or web views)
•	Use lowercase letters and separate words using hyphens or underscores.
Example:
 ________________________________________
8. Template Style
•	Maintain proper HTML structure with consistent indentation and readability.


Example:
 ________________________________________
9. Code Readability
•	Break large tasks into smaller, reusable functions.
•	Use meaningful names and avoid abbreviations.
________________________________________
10. Code Reusability
•	Reuse logic using utility functions or classes.
•	Avoid duplicating logic across different modules.
________________________________________
11. Testing and Quality Assurance
•	Use unittest or pytest for validating add_to_cart() and sort_books() features.
Example:
 ________________________________________
12. Security
•	Sanitize and validate all user inputs.
•	Prevent sorting manipulation or injection in URLs and forms.


