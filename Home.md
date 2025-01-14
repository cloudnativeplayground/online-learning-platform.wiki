# Online Learning Platform

Welcome to the **Online Learning Platform** repository! This project is an open-source initiative aimed at creating a comprehensive platform for managing courses, video streaming, quizzes, and certifications. Below you will find all the details you need to get started, contribute, and learn about this project.

---

## Overview
- **Name:** Online Learning Platform
- **Description:** A platform for managing courses, video streaming, and progress tracking.
- **Features:**
  - Course management
  - Quizzes
  - Certification
- **Focus Technologies:**
  - Spring Boot
  - MySQL
  - Containerized deployment using Docker
- **License:** GNU General Public License v3.0 ([[LICENSE](https://chatgpt.com/blob/main/LICENSE)](../blob/main/LICENSE))

---

## Project Structure
```plaintext
online-learning-platform/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── cloudnativeplayground/
│   │   │           └── onlinelearningplatform/
│   │   │               ├── OnlineLearningPlatformApplication.java
│   │   │               ├── controller/
│   │   │               ├── model/
│   │   │               ├── repository/
│   │   │               └── service/
│   │   └── resources/
│   └── test/
├── Dockerfile
├── docker-compose.yml
├── .gitignore
├── LICENSE
├── README.md
```

---

## Features
1. **Course Management**
   - Create, update, and delete courses.
   - Assign quizzes and certifications to courses.

2. **Quizzes**
   - Design and manage quizzes.
   - Associate quizzes with courses.

3. **Certifications**
   - Manage certifications for course completion.
   - Generate and download certificates.

4. **User Dashboard**
   - Track course progress.
   - View quiz and certification statuses.

---

## Getting Started
### Prerequisites
- Java 17
- Maven 3.8+
- Docker (optional for containerized deployment)
- MySQL 8.0+

### Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/cloudnativeplayground/online-learning-platform.git
   cd online-learning-platform
   ```

2. Build the project:
   ```bash
   mvn clean install
   ```

3. Configure the database connection in `src/main/resources/application.properties`:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
   ```

4. Run the application:
   ```bash
   mvn spring-boot:run
   ```

5. Access the application at [http://localhost:8080/](http://localhost:8080).

---

## API Documentation
- Swagger UI is available at [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html).
- OpenAPI documentation can be accessed at [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs).

---

## Contributing
We welcome contributions! Follow these steps to get involved:
1. Fork the repository.
2. Create a feature branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Commit your changes:
   ```bash
   git commit -m "Add your commit message"
   ```
4. Push to the branch:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Open a Pull Request.

---

## License
This project is licensed under the GNU General Public License v3.0. See the [[LICENSE](https://chatgpt.com/blob/main/LICENSE)](../blob/main/LICENSE) file for details.

---

## Maintainer
- **Aditya Pratap Bhuyan**
  - Role: Senior Architect, Developer, Instructor, and Author
  - Profile: [[LinkedIn](https://linkedin.com/in/adityabhuyan)](https://linkedin.com/in/adityabhuyan)

---

## Contact
For issues or feature requests, please open an issue on [[GitHub](https://github.com/cloudnativeplayground/online-learning-platform/issues)](https://github.com/cloudnativeplayground/online-learning-platform/issues).

Happy Learning!