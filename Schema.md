## users
|column|datatype|details|
|------|--------|-------|
| id |integer | not null, primary key |
|username|string| not null, indexed |
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|location|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|


## groups
|column|datatype|details|
|------|--------|-------|
| id| integer| not null, primary key |
|organizer_id|integer|not null, indexed, foreign key|
|name | string |not null, unique |
|description | text| not null|
|category| string |not null |
|location|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## events
|column|datatype| details|
|------|--------|--------|
|id| integer |not null, primary key |
|group_id | integer| not null, indexed, foreign key|
|name| string | not null|
|description | text |not null|
|location | text |not null|
|date | date |not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## memberships (joins table)
|column|datatype|details|
|------|--------|-------|
|id|integer|not null, indexed, primary key|
|user_id|integer|not null, foreign key|
|group_id|integer|not null, foreign key|

## rsvps (joins table)
|column|datatype|details|
|------|--------|-------|
|id|integer|not null, indexed, primary key|
|user_id|integer|not null, foreign key|
|event_id|integer|not null, foreign key|

## interests
|column|datatype|details|
|------|--------|-------|
|id|integer|not null, indexed, primary key|
|interest|string|not null|

## user_interests (joins table)
|column|datatype|details|
|------|--------|-------|
|id|integer|not null, indexed, primary key|
|user_id|string|not null, foreign key|
|interest_id|string|not null, foreign key|

## group_categories (joins table)
|column|datatype|details|
|------|--------|-------|
|id|integer|not null, indexed, primary key|
|group_id|string|not null, foreign key|
|interest_id|string|not null, foreign key|