# Job Portal Web App

A hands-on project to master the fundamentals of building web applications with Spring Boot.

## Tech Stack

* **Spring Boot 4.0.2** & **Java 25** (Cutting edge!)
* **JSP & JSTL** for the frontend templates
* **Bootstrap 5** for a clean, responsive UI
* **Maven** for project and dependency management

## What I Learned & Practiced

### 1. Mastering the MVC Flow

I learned how to move data around an app. I practiced using **Controllers** to pick up requests and **Models** to carry that data over to the **JSP** pages. It’s all about making sure the right information gets to the right screen.

### 2. Building a Solid Layered Architecture

I practiced the "Clean Code" way by splitting the app into layers:

* **Controllers** for handling the web traffic.
* **Services** for the "brain" (business logic).
* **Repositories** for managing the data (currently using an `ArrayList` to simulate a database).

### 3. Handling Forms & Data Binding

I practiced building real-world forms. I learned how to use `@ModelAttribute` to automatically "map" what a user types in a browser directly into a Java Object. It saves a ton of manual work and prevents errors.

### 4. Dependency Injection (DI)

I got comfortable with `@Autowired`. Instead of creating objects manually (which makes code hard to test), I let Spring inject them where they are needed. 

### 5. Troubleshooting & Configuration

I spent time figuring out how to make **JSP** work with modern **Spring Boot**. I learned how to configure `application.properties` and tweak `pom.xml` to ensure the web resources are packaged and served correctly.

## How to Run

1. **Build:** `mvn clean install`
2. **Start:** Run `JobAppApplication.java` or use `mvn spring-boot:run`
3. **Browse:** Go to `http://localhost:8081`
