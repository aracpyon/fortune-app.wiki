## USER

| COLUMN NAME     | DATATYPE | DETAILS             |
|-----------------|----------|---------------------|
| id              | integer  | primary key         |
| username        | string   | not null, unique    |
| email           | string   | not null, unique    |
| birth_date      | date     | not null            |
| zodiac          | integer  |                     |
| kids            | integer  | not null            |
| marriage        | integer  | not null            |
| personality     | integer  | not null            |
| password_digest | string   | not null, encrypted |
| session_token   | string   | not null, unique    |
| created_at      | datetime | not null            |
| updated_at      | datetime | not null            |

## FORTUNE

| COLUMN NAME  | DATATYPE | DETAILS               |
|--------------|----------|-----------------------|
| id           | integer  | not null, primary key |
| favorability | string   | not null              |
| sentence     | string   | not null              |
| created_at   | datetime | not null              |
| updated_at   | datetime | not null              |

favorability is negative, positive, or super positive

## CALCULATIONS

| COLUMN NAME  | DATATYPE | DETAILS               |
|--------------|----------|-----------------------|
| id           | integer  | not null, primary key |
| USER_1       | integer  | not null              |
| USER_2       | integer  | not null              |
| FORTUNE_ID   | integer  | not null              |
| percentage   | integer  | not null              |
| created_at   | datetime | not null              |
| updated_at   | datetime | not null              |
