```mermaid
erDiagram
    INSTRUCTORS ||--o{ COURSES : "ведет"
    STUDENTS ||--o| STUDENT_PROFILES : "имеет"
    STUDENTS ||--o{ STUDENT_COURSES : "записан на"
    COURSES  ||--o{ STUDENT_COURSES : "включает"

    INSTRUCTORS {
        bigint id PK
        varchar first_name
        varchar last_name
        varchar patronymic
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
        varchar patronymic
        varchar email UK
    }
    STUDENT_PROFILES {
        bigint student_id PK, FK
        varchar phone
        varchar city
        text bio
    }
    STUDENT_COURSES {
        bigint student_id PK, FK
        bigint course_id PK, FK
    }
```
