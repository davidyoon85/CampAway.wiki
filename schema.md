# Database Schema

## users

| column name     | data type | details
|-----------------|-----------|--------------------------
| id              | integer   | not null, primary key
| firstname       | string    | not null
| lastname        | string    | not null
| email_address   | string    | not null, indexed, unique
| password_digest | string    | not null
| session_token   | string    | not null, indexed, unique
* index on email_address, unique: true
* index on session_token, unique: true

## reviews

 column name	| data type | details
----------------|-----------|--------------------------
id	        | integer   | not null, primary key
body	        | string    | not null
author_id       | integer   | not null, indexed, foreign key
listing_id      | integer   | not null, indexed, foreign key
* author_id references users
* listing_id references listing


## listing

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key
title	       | string    | not null
address        | string    | not null
description    | text      | not null
price          | integer   | not null
host_id        | integer   | not null, indexed, foreign key
host_pic_id    | integer   | indexed, foreign key
visitor_id     | integer   | indexed, foreign key
essentials     | text      | 
camp_area      | text      | 
details        | text      | 
activities     | text      | 
terrain        | text      | 
amenities      | text      | 
photo          | binary    | 
* host_id references users
* host_pic_id references users photos
* visitor_id references users

## photos

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key
listing_id     | integer   | not null, indexed, foreign key
image_url      | string    | not null