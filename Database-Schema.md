# Schema Information

## Users
column name     | data type | details
----------------|-----------|-----------------------
id              | integer   | not null, primary key
Fname           | string    | not null
Lname           | string    | not null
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

## List
column name | data type | details
------------|-----------|-----------------------
id          | integer   | not null, primary key
title       | string    | not null, indexed
task_id     | integer   | not null, (references task)
