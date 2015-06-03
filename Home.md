# **Welcome to the CSI-events-api wiki!**

### To retrieve events list:
_`URL/events.php`_


Returns JSON:
[{"name":"test","id":"30"},{"name":"check","id":"29"}]


### To add new event: 
_`URL/new.php?event=[event name]`_


Returns JSON:
{"msg": "Success or error message"}


### For attendance: 
_`URL/attendance.php?reg=[registration number]&&event_id=[event id]`_


Returns JSON:
{"msg": "Success or error message"}