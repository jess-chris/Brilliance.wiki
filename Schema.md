
![Brilliance (1)](https://user-images.githubusercontent.com/64080898/160933838-fac4f2ec-ddb2-4871-aa21-14be512f5f21.png)


** Users
|column|data type|details|
|id|integer|not null, primary key|
|username|string|not null, unique|
|email|string|not null, unique|
|hashedPassword|string|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

** Annotations 
|column|data type|details|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key|
|track_id|integer|not null, foreign key|
|content|text|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

- user_id references users table
- track_id references tracks table

** Tracks
|column|data type|details|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key|
|title|string(50)|not null|
|lyrics|text|not null|
|artist|string(50)|not null|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

- user_id references users table

** Comments
|column|data type|details|
|id|integer|not null, primary key|
|user_id|integer|not null, foreign key|
|annotation_id|integer|foreign key|
|track_id|integer|foreign key|
|content|text|not null|
|vote_score|integer|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

- user_id references users table 
- annotation_id references annotations table
- track_id references tracks table

