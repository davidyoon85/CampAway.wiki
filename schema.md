# Database Schema

## users

| column name     | data type | details
|-----------------|-----------|--------------------------
| id              | integer   | not null, primary key
| username        | string    | not null
| first_name      | string    | not null
| last_name       | string    | not null
| zip_code        | integer   | not null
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


## spots

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key
title	       | string    | not null
lat_long       | string    | not null
description    | text      | not null
price          | integer   | not null
group_size     | integer   | not null
host_id        | integer   | not null, indexed, foreign key
campfire       | boolean   | default false
toilet         | boolean   | default false
pets_allow     | boolean   | default false
kitchen        | boolean   | default false
table          | boolean   | default false
bins           | boolean   | default false
water          | boolean   | default false
shower         | boolean   | default false
wifi           | boolean   | default false
check_in       | string    | not null
check_out      | string    | not null
* host_id references users

## booking

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key

## photos

column name    | data type |	details
---------------|-----------|--------------------------
id	       | integer   | not null, primary key
listing_id     | integer   | not null, indexed, foreign key
image_url      | string    | not null
* listing_id references listing