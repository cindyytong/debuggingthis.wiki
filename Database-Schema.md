### ```users``` 
| column name     | data type | details                                    |  
|-----------------|-----------|--------------------------------------------|
| id              | integer   | null: false, primary key                      | 
| email           | string    | null: false, indexed, unique                  |
| first_name           | string    | null: false                  |
| last_name           | string    | null: false                  |
| user_role           | string    | null: false, in ['student', 'coach']                  |
| password_digest | string    | null: false, indexed, unique                  | 
| session_token   | string    | null: false, indexed, unique                  | 
| session_token   | string    | null: false, indexed, unique                  |   
| created_at      | datetime  | not null                                   |  
| updated_at      | datetime  | not null                                   |  

index users on:
* email
* session_token
* password_digest 


### ```profiles``` 
| column name     | data type | details                                    |  
|-----------------|-----------|--------------------------------------------|
| id              | integer   | null: false, primary key                      | 
| user_id           | integer    | null: false, foreign key, dependent                  |
| img_url         | string    | null: false, default image                  |
| linkedin_url          | string    | max 255                  |
| github_url          | string    | max 255                  |
| resume_url          | string    | max 255                  |
| cover_letter_url          | string    | max 255                  |  
| created_at      | datetime  | not null                                   |  
| updated_at      | datetime  | not null                                   |  

index users on:
* email
* session_token
* password_digest 

