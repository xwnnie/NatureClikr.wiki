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
|url|string(255)|not null, unique|
|userId|integer|not null|
|tagId|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references Users table
* tagId references Tags table

#  Tags
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
| name | string | not null, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

#  Faves
|column name | data type | details  |
|------------|-----------|----------|
|   id       | integer   | not null, primary key|
|userId|integer|not null|
|photoId|integer|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* userId references Users table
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





