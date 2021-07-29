### `users`

| **column name**  | **data type** | **details**               |
|------------------|---------------|---------------------------|
| `id`             | integer       | not null, primary key     |
| `name`           | string        | not null, indexed         |
| `email`          | string        | not null, indexed, unique |
| `cash_balance`   | integer       | not null                  |
| `password_digest`| string        | not null                  |
| `transactions`   | array         | not null                  |
| `session_token`  | string        | not null, indexed, unique |
| `created_at`     | datetime      | not null                  |
| `updated_at`     | datetime      | not null                  |
- index on `email, unique: true`
- index on `session_token, unique: true`

### `transactions`

| **column name**| **data type** | **details**                    |
|----------------|---------------|--------------------------------|
| `id`           | integer       | not null, primary key          |
| `user_id`      | integer       | not null, indexed, foreign key |
| `stock`        | string        | not null                       |
| `price`        | decimal(18,2) | not null                       |
| `quantity`     | integer       | not null                       |
| `created_at`   | datetime      | not null                       |
| `updated_at`   | datetime      | not null                       |
- index on `user_id`