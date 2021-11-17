## `users`
***
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|first_name|string|not null, indexed, unique|
|last_name|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|birth_date|date|not null|
|gender|string|not null|
|hometown|string|---|
|school|string|---|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `posts`
***
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `likes`
***
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|post_id|integer|not null, foreign key|
|user_id|integer|not null, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `comments`
***
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|author_id|integer|not null, indexed|
|post_id|integer|not null, indexed|
|body|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## `friends`
***
|column name|data type|details|
|---|---|---|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed|
|friend_id|integer|not null, indexed|
|is_friend|boolean|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|