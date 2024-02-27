# **Database Schema**

![Advanture-2024](https://github.com/thechee/advanture-2024/assets/105754333/45fc0dd9-eb62-4869-8ef8-ba22488d1c7c)

## `users`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| first_name        | string    | not null,             |
| last_name         | string    | not null,             |
| email             | string    | not null, unique      |
| hashed-password   | string    | not null              |
| profile_image_url | string    |                       |
| created_at        | datetime  | not null              |
| updated-at        | datetime  | not null              |

## `vans`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| user_id           | integer   | not null              |
| year              | integer   | not null              |
| make_id           | integer   | not null              |
| model_id          | integer   | not null              |
| miles             | integer   | not null              |
| address           | string    | not null              |
| city              | string    | not null              |
| state             | string    | not null              |
| zip_code          | integer   | not null              |
| rental_rate       | integer   | not null              |
| description       | text      | not null              |
| distance_included | integer   |                       |
| mpg               | integer   | not null              |
| doors             | integer   | not null              |
| seats             | integer   | not null              |
| fuel_type_id      | integer   | not null              |

## `van_images`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| van_id      | integer   | not null              |
| url         | text      | not null              |
| preview     | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `makes`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| make        | string    | not null              |

## `models`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| make_id     | integer   | not null              |
| model       | string    | not null              |

## `fuel_types`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| fuel_type   | string    | not null              |

## `van_features`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| feature_id  | integer   | not null              |
| van_id      | integer   | not null              |

## `features`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| feature     | string    | not null              |

## `favorites`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| van_id      | integer   | not null              |
| user_id     | integer   | not null              |

## `bookings`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| van_id      | integer   | not null              |
| start_date  | datetime  | not null              |
| end_date    | datetime  | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `reviews`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| van_id      | integer   | not null              |
| review      | text      | not null              |
| stars       | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `ratings`

| column name   | data type | details               |
| ------------- | --------- | --------------------- |
| id            | integer   | not null, primary key |
| user_id       | integer   | not null              |
| van_id        | integer   | not null              |
| cleanliness   | integer   | not null              |
| maintenance   | integer   | not null              |
| communication | integer   | not null              |
| convenience   | integer   | not null              |
| accuracy      | integer   | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
