## Server Messages
> `dictionary = {<type>, <property>, <values = {<attribute = parameters>}> }`

_example_: `msg = {"type": "state", "property": "users", "values": {"count": 1}}`

## Client Messages (Internal)
### -> Router
This module accepts incoming JSON messages and routes them to the module identified by 'type'.
> `{<type>:str, <property>:str, <values>:dict}`

* **type**: The 'mode' module that will process the message
<BR>⚬ 'system'
* **property**: The 'property' managed by the mode processor
<BR>⚬ 'network'
* **values**: The event triggers for listeners in the mode processor
<BR>⚬ {&lt;error&gt;: "bad_server_ip"}

### -> Notification Manager
This module formats and displays messages on the notification panel
> `{<mode_action>:dict, <text>:str, <priority>:int, 'alert_type':str}`

* **mode_action**: The action triggered when clicking on a notification 
<BR>⚬ _See below: Notification Manager -> mode_action_
* **text**: The string value to be displayed in the notification panel
* **priority**: Allows alerts to be displayed as blocking gui elements
<BR>⚬ (3) display in order of receipt; (2) display at top of list; (1) display as blocking alert
* **alert_type**: The string value of an alert display type

### -> Notification Manager -> `mode_action`
A dictionary specifying the action to trigger when the notification is clicked.
> `{<target>:str, <action>:str, <view>:dict}`
* **target**: The 'mode' module to process message (identical values to 'type')
<BR>⚬ 'settings'
* **action**: The 'action' managed by the mode processor (similar purpose as 'property')
<BR>⚬ 'display_menu'
* **view**: The gui to display that corresponds with this notification action
<BR>⚬ {&lt;menu&gt;: "network"}