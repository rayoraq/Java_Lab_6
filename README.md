```mermaid
erDiagram
    INSTRUCTORS ||--o{ COURSES : "ведёт (1:N)"
    STUDENTS ||--o| STUDENT_PROFILES : "имеет (1:1)"
    STUDENTS ||--o{ STUDENT_COURSES : "записан"
    COURSES  ||--o{ STUDENT_COURSES : "содержит"

    INSTRUCTORS {
        bigint id PK
        varchar full_name
        varchar email UK
    }
    COURSES {
        bigint id PK
        varchar title
        text description
        numeric price
        bigint instructor_id FK
    }
    STUDENTS {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar email UK
    }
    STUDENT_PROFILES {
        bigint id PK
        bigint student_id FK, UK
        varchar phone
        varchar city
        text bio
    }
    STUDENT_COURSES {
        bigint student_id PK, FK
        bigint course_id PK, FK
    }
```
