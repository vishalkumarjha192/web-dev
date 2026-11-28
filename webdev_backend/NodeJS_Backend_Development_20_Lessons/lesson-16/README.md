# Lesson 16 – Low-Level Design (LLD) & SOLID Principles in Node.js

> Category: Architecture

## Learning objectives
Understand HLD vs LLD, separation of concerns, SOLID, MVC, service/repository patterns, dependency injection and refactoring.

## HLD vs LLD
- HLD: system components, boundaries, deployment and interactions.
- LLD: detailed modules, interfaces, data structures and component behavior.

## Separation of concerns
Keep each module focused. Route declarations should not contain large amounts of business logic or persistence code.

## SOLID
- **S – Single Responsibility:** one coherent reason for a module to change.
- **O – Open/Closed:** open for extension, closed for modification where practical.
- **L – Liskov Substitution:** implementations should be substitutable without breaking expected behavior.
- **I – Interface Segregation:** prefer focused interfaces.
- **D – Dependency Inversion:** high-level policy should depend on abstractions, not concrete details.

## MVC
```text
Request -> Route -> Controller -> Model/Service
                         |
                         v
                      Response
```
Model represents data/persistence; Controller coordinates HTTP input/output; View handles presentation (often a separate React frontend in API projects).

## Service and repository patterns
Service contains business logic:
```js
class StudentService {
  constructor(studentRepository) {
    this.studentRepository = studentRepository;
  }
  createStudent(data) {
    return this.studentRepository.create(data);
  }
}
```
Repository abstracts persistence:
```js
class StudentRepository {
  constructor(StudentModel) { this.Student = StudentModel; }
  create(data) { return this.Student.create(data); }
  findById(id) { return this.Student.findById(id); }
}
```

## Dependency injection
Pass dependencies into a component instead of constructing them internally. This reduces coupling and makes unit tests easier.

## Suggested architecture
```text
routes -> controllers -> services -> repositories -> database
```

## Refactoring practical
Take one large Express route and separate route definition, controller, service, repository, validation and error handling.

## Interview / viva
1. HLD vs LLD?
2. Explain SOLID.
3. What is separation of concerns?
4. What is MVC?
5. Service vs repository?
6. What is dependency injection?

## Assignments
1. Draw HLD and LLD for Student Management.
2. Refactor CRUD into controller/service/repository.
3. Inject a repository into a service.
4. Test a service with a fake repository.
