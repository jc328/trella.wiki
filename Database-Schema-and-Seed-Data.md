## DB Schemas

## Users

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
name | string | not null
email | string | not null, unique
password | string | not null
salt | string | not null, unique
session_token | string | not null, unique
created_at | datetime | not null
updated_at | datetime | not null

## Boards

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
title | string | not null
owner_id | integer | foreign_key, not null
favorite | bool | default: false
archive | bool | default: false
created_at | datetime | not null
updated_at | datetime | not null

## Lists
column name | data type | details
------| ----------| -------
id | integer | primary key, not null
title | string | not null
board_id | integer | foreign_key, not null
archive | bool | default: false
created_at | datetime | not null
updated_at | datetime | not null

## Cards
column name | data type | details
------| ----------| -------
id | integer | primary key, not null
title | string | not null
description | string | not null
comments | string | not null
list_id | integer | foreign_key, not null
created_at | datetime | not null
updated_at | datetime | not null

## Permissions
column name | data type | details
------| ----------| -------
id | integer | primary key, not null
user_id | integer | foreign_key, not null
board_id | integer | foreign_key, not null
admin | bool | default: false
edit | bool | default: false
read | bool | default: true
created_at | datetime | not null
updated_at | datetime | not null


***

## Seed Data