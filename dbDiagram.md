# Travel Packages Website

## Database Diagram

```mermaid
erDiagram

    AUTH_USERS ||--|| PROFILES : has
    DESTINATIONS ||--o{ PACKAGES : has
    CATEGORIES ||--o{ PACKAGES : classifies

    PACKAGES ||--o{ PACKAGE_IMAGES : has
    PACKAGES ||--o{ PACKAGE_ITINERARY : has
    PACKAGES ||--o{ BOOKING_REQUESTS : receives

    AUTH_USERS {
        uuid id PK
        text email
        timestamp created_at
    }

    PROFILES {
        uuid id PK
        text full_name
        text phone
        text role
    }

    DESTINATIONS {
        uuid id PK
        text name
        text country
    }

    CATEGORIES {
        uuid id PK
        text name
        text slug
    }

    PACKAGES {
        uuid id PK
        uuid destination_id FK
        uuid category_id FK
        text title
        numeric price
        text currency
        int days
        int nights
        text status
    }

    PACKAGE_IMAGES {
        uuid id PK
        uuid package_id FK
        text image_url
    }

    PACKAGE_ITINERARY {
        uuid id PK
        uuid package_id FK
        int day_number
        text title
        text description
    }

    BOOKING_REQUESTS {
        uuid id PK
        uuid package_id FK
        text customer_name
        text phone
        text status
    }

```
