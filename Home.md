Welcome to the CSI-events-api wiki!

To retrieve events list: URL/events.php
Returns JSON:
[{"name":"test","id":"30"},{"name":"check","id":"29"}]


To add new event: URL/new.php?event=<event name>
Returns JSON:
{"msg": "Success or error message"}


For attendance: URL/attendance.php?reg=<registration number>&&event_id=<event id>
Returns JSON:
{"msg": "Success or error message"}