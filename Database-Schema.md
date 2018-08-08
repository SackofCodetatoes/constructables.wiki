Database Schema: 

**Users**

| column name     | data type| details         |
| -------------   |--------- | -----                     |
| id              | integer  | not-null, primary key     |
| username        | string   | not-null, unique, indexed |
| email           | string   | not-null, unique, indexed |
| img_url         | string   |                           |
| password_digest | string   | not-null                  |
| session_token   | string   | not-null, unique, indexed |
| created_at      | datetime | not-null                  |
| updated_at      | datetime | not-null                  |


**Projects**

| column name     | data type         | details  |
| -------------   |------------| -----|
| id              | integer    | not-null, primary key |
| user_id         | integer    | not-null, primary key |
| title           | string     | not-null |
| description     | text       | not-null |
| created_at      | datetime   | not-null |
| updated_at      | datetime   | not-null |

*  Foreign key: user_id => Users.id

**Steps**

| column name     | data type  | details  |
| -------------   |------------| -----    |
| id              | integer    | not-null, primary key |
| project_id      | integer    | not-null |
| title           | string     | not-null |
| body            | text       | not-null |
| step-index      | integer    | not-null |
| created_at      | datetime   | not-null |
| updated_at      | datetime   | not-null |

 *  Foreign key: project_id => Projects.id


**Comments**

| column name      | data type  | details  |
| -------------    |---------   | -----    |
| id               | integer    | not-null, primary key |
| project_id       | integer    | not-null |
| user_id          | integer    | not-null |
| parent_comment_id| id         |          |
| created_at       | datetime   | not-null |
| updated_at       | datetime   | not-null |

*  Foreign key: user_id => Users.id
*  Foreign key: project_id => projects.id
*  Foreign key: parent_comment_id => comments.id

