## ER-диаграмма: учёт лабораторных исследований

Краткий вариант диаграммы:

```mermaid
erDiagram
    PATIENT ||--o{ REFERRAL : gets
    DOCTOR ||--o{ REFERRAL : issues
    REFERRAL o{--|{ TESTS : includes

    PATIENT {
        string Patient_id PK
        string name
        string email
        date birth_date
    }

    DOCTOR {
        string Doctor_id PK
        string first_name
        string second_name
    }

    REFERRAL {
        string ref_number PK
        date issue_date
        string state
        int Doctor_id FK
        int patient_id FK
    }

    TESTS {
        int test_code
        string test_name
        string test__ref_value
        string test_unit
    }
```

