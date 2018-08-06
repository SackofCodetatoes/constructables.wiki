Database Schema: 

**Users**

| column name     | data type         | details  |
| ------------- |------------| -----|
| id           | integer| not-null, primary key |
| username    | string | not-null, unique, indexed |
| email       | string| not-null, unique, indexed |
| password_digest | string | not-null|
| session_token   | string| not-null, unique, indexed |
| created_at   | datetime| not-null |
| updated_at | datetime| not-null |

**Projects**

| column name     | data type         | details  |
| ------------- |------------| -----|
| id           | integer| not-null, primary key |
| title    | string | not-null |
| body    | text | not-null |
| created_at   | datetime| not-null |
| updated_at | datetime| not-null |

**Comments**

| column name     | data type         | details  |
| ------------- |------------| -----|
| id           | integer| not-null, primary key |
| project_id    | integer | not-null |
| user_id    | integer | not-null |
| upvotes   | integer| not-null |
| parent_comment_id | id|  |
| created_at   | datetime| not-null |
| updated_at | datetime| not-null |

