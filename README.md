```mermaid
   erDiagram
    INSTRUCTORS ||--o{ COURSES : "ведет"
    COURSES ||--o{ STUDENTS : "учатся"
    STUDENTS ||--o| STUDENT_PROFILES : "имеет"

    INSTRUCTORS {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar patronymic
        varchar email UK
    }
    COURSES {
        bigint id PK
        varchar title UK
        text description
        numeric price
        bigint instructor_id FK
    }
    STUDENTS {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar patronymic
        varchar email UK
        bigint course_id FK "может быть NULL"
    }
    STUDENT_PROFILES {
        bigint id PK
        bigint student_id FK, UK
        varchar phone
        varchar city
        text bio
    }

```
