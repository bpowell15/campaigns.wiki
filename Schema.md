```
Users
``` 
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
|email        | string    | not null, indexded, unique| 
|fname        | string    |                           |
|lname        | string    |                           |
|campaign_ids | string    | array: true, default: [], indexed, foreign key  |
|company_name | string    |                           | 
|phone_number | integer   |                           |
|pw_digest    | string    | not null                  | 
| plan | string | not null | 
|session_token| string    | not null, indexed, unique | 
|created_at   | datetime  | not null                  | 

```
Campaigns 
```
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     | 
| title       | string    | not null, unique, indexed | 
| start       | datetime  | not null                  | 
| end         | datetime  | not null                  | 
| type        | string    | not null                  | 
| user_id     | integer   | not null, unique, indexed, foreign key          | 
|subscriber_id| integer   | not null, array: true, default: [], indexed, foreign key |
|created_at   | datetime  | not null| 
``` 
Subscribers 
``` 
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|
| fname | string | not null | 
| lname | string | not null | 
| email | string | not null, unique | 
| type | string | not null, default: subscriber | 
| last_activity | datetime | not null | 
| created_at | datetime | not null | 
