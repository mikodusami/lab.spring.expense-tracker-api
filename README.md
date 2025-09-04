# Expense Tracker

![Expense Tracker](app_preview.png)

## TL;DR
The Expense Tracker is a Java-based web application built with Spring Boot, Spring Data JPA, MySQL, and Hibernate. It enables users to manage expenses by creating, finding, updating, and deleting records, with categorization by expense type and payment method. Designed for simplicity and functionality, it supports console-based interaction for expense tracking.

## Skills Demonstrated
- **Programming Languages**: Java (JDK 21)
- **Frameworks and Libraries**: Spring Boot (v3.3.0), Spring Data JPA, Hibernate
- **Database Management**: MySQL, MySQL Connector/J for runtime database connectivity
- **Data Access**: Implementation of Data Access Object (DAO) pattern for CRUD operations
- **Enum Usage**: Defined `ExpenseCategory` and `ExpensePaymentMethod` enums for structured categorization
- **Console-Based UI**: Built with `ProgramConsoleInput` and `ProgramConsoleOutput` for user interaction
- **Build Tools**: Maven for dependency management and project builds
- **Project Management**: Structured application design with clear separation of concerns (domain model, data access, and UI)

## Overview
The Expense Tracker is a lightweight Java application designed to help users efficiently manage their personal expenses. It provides core functionality to create, retrieve, update, and delete expense records, with support for categorizing expenses by type (e.g., food, utilities) and payment method (e.g., cash, credit). The application leverages Spring Boot for rapid development, Spring Data JPA for seamless database interactions, and MySQL for persistent storage. Its console-based interface ensures straightforward user interaction, making it ideal for users seeking a simple yet robust expense management tool.

## Features
- **Create Expenses**: Add new expenses with details like title, amount, category, and payment method.
- **Retrieve Expenses**: Search expenses by ID, category, or payment method, or view all expenses.
- **Update Expenses**: Modify existing expense details as needed.
- **Delete Expenses**: Remove unwanted expense records.
- **Categorization**: Use predefined `ExpenseCategory` and `ExpensePaymentMethod` enums for consistent expense classification.
- **Console Interface**: Interact via a command-line interface for input (`ProgramConsoleInput`) and output (`ProgramConsoleOutput`).

## Technologies Used
- **Java**: Core programming language (JDK 21).
- **Spring Boot**: Framework for building the application (v3.3.0).
- **Spring Data JPA**: Simplifies database operations with repository abstractions.
- **Hibernate**: ORM for mapping Java objects to MySQL database tables.
- **MySQL**: Relational database for storing expense data.
- **Maven**: Build automation tool for dependency management and packaging.

## Getting Started
1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   ```
2. **Configure the Database**:
   - Install MySQL and create a database.
   - Update the `application.properties` file in `src/main/resources` with your MySQL connection details (e.g., URL, username, password).
3. **Build the Application**:
   ```bash
   mvn clean install
   ```
4. **Run the Application**:
   ```bash
   mvn spring-boot:run
   ```
5. **Interact with the Application**:
   - Follow the console prompts to manage expenses using the command-line interface.

## Usage
- Launch the application using Maven.
- Use the console interface (`ProgramRunner`) to navigate options for creating, finding, updating, or deleting expenses.
- Input is handled via `ProgramConsoleInput`, and outputs are displayed through `ProgramConsoleOutput`.
- Expenses are stored in MySQL, with data access managed by `ExpenseDAO` and its implementation `ExpenseDAOImp`.

## Contributing
Contributions are encouraged! To contribute:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes (`git commit -m "Add your feature"`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a pull request.

Please report issues or suggest improvements via the repository’s issue tracker.

## License
This project is licensed under the [MIT License](LICENSE).

## Future Improvements
- Add a web-based UI using Spring MVC or a frontend framework like React.
- Implement user authentication for personalized expense tracking.
- Add reporting features (e.g., monthly expense summaries or visualizations).
- Expand database support to include PostgreSQL or other systems.
- Introduce unit tests using Spring Boot Test for improved reliability.

## Contact
For questions or feedback, please open an issue on the repository or contact the project maintainer.
