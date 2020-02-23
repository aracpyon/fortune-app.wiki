## FORTUNE

| COLUMN NAME   | DATA TYPE     | DETAILS                   |
| ------------- |:-------------:| :-------------------------|
| id            | integer       | not null, primary key     |
| favorability  | string        | not null                  |
| sentence      | string        | not null                  |
| created_at    | datetime      | not null                  |
| updated_at    | datetime      | not null                  |

favorability is negative, positive, or super positive