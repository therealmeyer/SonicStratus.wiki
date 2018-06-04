## `Users`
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
* `User has_many :tracks, :comments` 
## `Tracks`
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
* `user_id` references `Users` table
* `Track belongs_to :user`
## `Comments`
|column name|data type| details|
|:---|:---:|:---|
|id|integer|not null, primary key|
|body|string|not null|
|track_id|integer|not null, indexed, foreign_key|
|user_id|integer|not null, indexed, foreign_key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references `Users` table
* `track_id` references `Tracks` table
* `Comment belongs_to :user`
* `Comment belongs_to :track`