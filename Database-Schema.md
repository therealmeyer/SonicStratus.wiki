## Users
|column name|data type| details|
|:---|:---:|:---|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null|
|profile_image_url|string| |
|header_image_url|string| |
|created_at|datetime|not null|
|updated_at|datetime|not null|
## Songs
|column name|data type| details|
|:---|:---:|:---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign_key|
|title|string|not null|
|description|text| |
|genre|string|not null|
|album_image_url|string|not null|
|year|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
## Comments
|column name|data type| details|
|:---|:---:|:---|
|id|integer|not null, primary key|
|body|string|not null|
|song_id|integer|not null, indexed, foreign_key|
|user_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

