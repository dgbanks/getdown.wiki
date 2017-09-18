## users
|column|datatype|details|
|------|--------|-------|
| id |integer |  |
|username|string|  |
|interests| array | |
|membership_id | integer | |
|group_id | integer | |
|rsvp_id | integer | |


## groups
|column|datatype|details|
|------|--------|-------|
| id| integer| |
|name | string | |
|description | text| |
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

