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
| `id`           | integer   | null: false                |
| `name`         | string    | null: false, index, unique |
| `email`        | string    | null: false, index, unique |
| `phone_number` | string    | null: false, index, unique |
| `rooms`        | integer   | null: false                |
| `created_at`   | datetime  | null: false                |
| `updated_at`   | datetime  | null: false                |

## `reservations`
| column      | data type | properties         |
|-------------|-----------|--------------------|
| `id`          | integer   | null: false        |
| `hotel_id`    | integer   | null: false, index |
| `customer_id` | integer   | null: false, index |
| `checkin`     | datetime  | null: false, index |
| `checkout`    | datetime  | null: false, index |
| `room_id`     | integer   | index              |
| `created_at`  | datetime  | null: false        |
| `updated_at`  | datetime  | null: false        |

## `reviews`
| column      | data type | properties         |
|-------------|-----------|--------------------|
| `id`          | integer   | null: false        |
| `hotel_id`    | integer   | null: false, index |
| `customer_id` | integer   | null: false, index |
| `rating`      | integer   | null: false        |
| `title`       | string    | null: false        |
| `body`        | text      | null: false        |
| `created_at`  | datetime  | null: false        |
| `updated_at`  | datetime  | null: false        |

## `favorites`
| column      | data type | properties         |
|-------------|-----------|--------------------|
| `id`          | integer   | null: false        |
| `hotel_id`    | integer   | null: false, index |
| `customer_id` | integer   | null: false, index |
| `created_at`  | datetime  | null: false        |
| `updated_at`  | datetime  | null: false        |
