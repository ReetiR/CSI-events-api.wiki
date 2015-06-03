# **Welcome to the CSI-events-api wiki!**

### To retrieve events list:
`_URL/events.php_`


Returns JSON:
[{"name":"test","id":"30"},{"name":"check","id":"29"}]


### To add new event: 
`_URL/new.php?event=[event name]_`


Returns JSON:
{"msg": "Success or error message"}


### For attendance: 
`_URL/attendance.php?reg=[registration number]&&event_id=[event id]_`


Returns JSON:
{"msg": "Success or error message"}