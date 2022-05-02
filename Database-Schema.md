
<img width="638" alt="diagram" src="https://user-images.githubusercontent.com/50897748/166175372-51bb0cea-78b9-47a2-91c9-16cb338f634e.png">






#  Users
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| username | string(30) | unique, not null|
| display_name | string(30) | not null|
| location | string(255) | |
|email|string|not null, unique|
|password|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


#  Photos
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name | string(255) | not null|
| location | string(255) | |
| description | text ||
|url|string(255)|not null|
|ownerId|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* ownerId references Users table


#  Faves
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|faveUserId|integer|not null|
|photoId|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* faveUserId references Users table
* photoId references Photos table


#  BONUS: Comments
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| content | text | not null|
|userId|integer|not null|
|photoId|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references Users table
* photoId references Photos table


# BONUS: Tags
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name | string(30) | unique, not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|






