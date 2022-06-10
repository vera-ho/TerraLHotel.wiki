## `users`
| column          | data type | properties                 |
|-----------------|-----------|----------------------------|
| `id`              | integer   | null: false                |
| `username`        | string    | null: false, index, unique |
| `email`           | string    | null: false, index, unique |
| `password_digest` | string    | null: false                |
| `session_token`   | string    | null: false, index, unique |
| `created_at`      | datetime  | null: false                |
| `updated_at`      | datetime  | null: false                |

## `hotels`
| column       | data type | properties                 |
|--------------|-----------|----------------------------|
| 'id'           | integer   | null: false                |
| 'name'         | string    | null: false, index, unique |
| 'email'        | string    | null: false, index, unique |
| 'phone_number' | string    | null: false, index, unique |
| 'rooms'        | integer   | null: false                |
| 'created_at'   | datetime  | null: false                |
| 'updated_at'   | datetime  | null: false                |

## `reservations`


## `reviews`


## `favorites`

