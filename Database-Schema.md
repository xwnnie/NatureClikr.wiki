
<img width="768" alt="natureclikr-diagram" src="https://user-images.githubusercontent.com/50897748/166066058-9bbef377-2fa7-4167-a1fe-f00a101e359f.png">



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
|width|int|not null|
|height|int|not null|
|src|string(255)|not null|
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





