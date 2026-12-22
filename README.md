```mermaid
   erDiagram
    INSTRUCTORS ||--o{ COURSES : "ведет"
    COURSES ||--o{ STUDENTS : "учатся"
    STUDENTS ||--o| STUDENT_PROFILES : "имеет"

    INSTRUCTORS {
        bigint id PK
        varchar last_name
        varchar first_name
        varchar middle_name "может быть NULL"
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
        varchar last_name
        varchar first_name
        varchar middle_name "может быть NULL"
        varchar email UK
        bigint course_id FK "может быть NULL"
    }
    STUDENT_PROFILES {
        bigint student_id PK, FK
        varchar phone
        varchar city
        text bio
    }
```
