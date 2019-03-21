# Database Schema

## users

| column name     | data type | details
|-----------------|-----------|--------------------------
| id              | integer   | not null, primary key
| firstname       | string    | not null, indexed
| lastname        | string    | not null, indexed
| email           | string    | not null, indexed, unique
| zipcode         | integer   | not null, indexed
| profile_photo   | binary    | 
| password_digest | string    | not null
| session_token   | string    | not null, indexed, unique
| created_at      | datetime  | not null
| updated_at      | datetime  | not null
* index on username, unique: true
* index on session_token, unique: true

## reviews

 column name	| data type | details
----------------|-----------|--------------------------
id	        | integer   | not null, primary key
body	        | string    | not null
recommend       | boolean   | 
author_id       | integer   | not null, indexed, foreign key
author_pic_id   | integer   | foreign key
created_at	| datetime  | not null
updated_at	| datetime  | not null
* author_id references users
* author_pic_id references users profile photos

## spots

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key
title	       | string    | not null
location       | string    | not null
description    | text      | not null
price          | integer   | not null
host_id        | integer   | not null, indexed, foreign key
host_pic_id    | integer   | indexed, foreign key
visitor_id     | integer   | indexed, foreign key
rating         | integer   | 
essentials     | text      | 
camp_area      | text      | 
details        | text      | 
available_date | hstore    | not_null
num_guests     | integer   | not null
activities     | text      | 
terrain        | text      | 
amenities      | text      | 
photo          | binary    | 
created_at     | datetime  | not null
updated_at     | datetime  | not null
* host_id references users
* host_pic_id references users photos
* visitor_id references users

