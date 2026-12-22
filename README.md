# javaee-spring-core-demo
Spring Boot MVC tutorial project covering Thymeleaf fragments and layouts, form handling, model attribute binding, a Book DTO and complex object rendering. Built with a layered architecture (Controller, Service, Repository, DTO, Entity). No database is used at this stage.

A hands-on tutorial project for learning the basics of web development with Spring Boot and Spring MVC. It uses a simple Book example to show how data moves from a web form through the application layers and back to the view.

## Topics Covered

- **Spring Core and Spring MVC:** dependency injection and request handling
- **Fragments and Layouts:** reusable page parts (header, footer, navigation) with Thymeleaf
- **Form Handling:** displaying, submitting and processing forms
- **Form Binding:** mapping form fields to model attributes with `th:object`, `th:field` and `@ModelAttribute`
- **Book DTO (Data Transfer Object):**
- **Complex Object Rendering:** displaying nested objects and collections in views

## Architecture

The project follows a layered architecture:

```
Controller → Service → Repository
```

| Layer | Responsibility |
|---|---|
| Controller | Handles HTTP requests and calls the Service |
| DTO | Carries form and view data |
| Service | Holds business logic and calls the Repository |
| Entity | Represents the domain and database model |
| Repository | Handles data access |

## Form Binding Flow

1. The Controller adds a `BookDTO` to the model.
2. The form binds its fields to that object.
3. On submit, Spring fills a `BookDTO` from the request using `@ModelAttribute`.
4. The Controller passes it to the Service, which maps it to an Entity and saves it through the Repository.
