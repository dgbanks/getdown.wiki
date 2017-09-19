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
|name | string |not null, unique |
|description | text| not null|
|category| string | |
|membership_id | integer| |
|members| array| |
|event_id| integer| |

## events
|column|datatype| details|
|------|--------|--------|
|id| integer | |
|name| string ||
|description | text ||
|group_id | integer| |
|attendees| array| |

