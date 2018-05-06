# Schema Information

## Users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
Fname           | string    | not null
username        | string    | not null, indexed, unique
email           | string    | not null, indexed, unique
password_digest | string    | not null
session_token   | string    | not null, indexed, unique

## Tasks
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
body        |  string   | not null
completed   | boolean   | not null
author_id   | integer   | not null, foreign key (references users), indexed
list_id     | integer   | optional

## hashtags
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
slogan | string | not null

## hashtaggings
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
chirp_id | integer | not null, foreign key (references chirps), indexed
hashtag_id | integer | not null, foreign key (references hashtags), indexed

## mentions
column name | data type | details
------------|-----------|-----------------------
id | integer | not null, primary key
user_id | integer | not null, foreign key (references users), indexed, part of a unique combination index with chirp_id
chirp_id | integer | not null, foreign key (references chirps), indexed, part of a unique combination index with user_id