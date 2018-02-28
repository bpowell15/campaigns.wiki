```
Users
``` 
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|
| id          | integer   | not null, primary key     |
|email        | string    | not null, indexded, unique| 
|fname        | string    |                           |
|lname        | string    |                           |
|campaign_ids | string    | array: true, default: []  |
|company_name | string    |                           | 
|phone_number | integer   |                           |
|pw_digest    | string    | not null                  | 
|session_token| string    | not null, indexed, unique | 
|created_at   | datetime  | not null                  | 

```
Campaigns 
```
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|

``` 
Subscribers 
``` 
| Column Name | Data Type | Details                   | 
|:-----------:|:---------:|:-------------------------:|
