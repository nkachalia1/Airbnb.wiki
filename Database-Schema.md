## Database Schema

### users:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    password_digest VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);



Certainly! You can present each table in a tabular format on GitHub Wiki using markdown. Here's how you can represent the Airbnb-like database schema in table form:

### Users Table

| Column Name    | Data Type    | Details                        |
| -------------- | ------------ | ------------------------------ |
| id             | SERIAL       | PRIMARY KEY                    |
| username       | VARCHAR(255) | NOT NULL                       |
| email          | VARCHAR(255) | NOT NULL                       |
| password_digest| VARCHAR(255) | NOT NULL                       |
| created_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |
| updated_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |

### Listings Table

| Column Name    | Data Type    | Details                        |
| -------------- | ------------ | ------------------------------ |
| id             | SERIAL       | PRIMARY KEY                    |
| title          | VARCHAR(255) | NOT NULL                       |
| description    | TEXT         |                                |
| price          | DECIMAL(10,2)| NOT NULL                       |
| owner_id       | INTEGER      | NOT NULL, REFERENCES users(id) |
| created_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |
| updated_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |

### Bookings Table

| Column Name    | Data Type    | Details                        |
| -------------- | ------------ | ------------------------------ |
| id             | SERIAL       | PRIMARY KEY                    |
| guest_id       | INTEGER      | NOT NULL, REFERENCES users(id) |
| listing_id     | INTEGER      | NOT NULL, REFERENCES listings(id) |
| check_in_date  | DATE         | NOT NULL                       |
| check_out_date | DATE         | NOT NULL                       |
| total_price    | DECIMAL(10,2)| NOT NULL                       |
| created_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |
| updated_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |

### Reviews Table

| Column Name    | Data Type    | Details                        |
| -------------- | ------------ | ------------------------------ |
| id             | SERIAL       | PRIMARY KEY                    |
| user_id        | INTEGER      | NOT NULL, REFERENCES users(id) |
| listing_id     | INTEGER      | NOT NULL, REFERENCES listings(id) |
| rating         | INTEGER      | NOT NULL                       |
| comment        | TEXT         |                                |
| created_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |
| updated_at     | TIMESTAMP    | DEFAULT CURRENT_TIMESTAMP      |