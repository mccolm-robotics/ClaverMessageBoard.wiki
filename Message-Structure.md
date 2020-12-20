## Server Messages
> `dictionary = {<type>, <property>, <values = {<attribute = parameters>}> }`

_example_: `msg = {"type": "state", "property": "users", "values": {"count": 1}}`

## Client Messages (Internal)
### -> Router
> `{<type>:str, <property>:str, <values>:dict}`

* **type**: The 'mode' module to process message
<BR>⚬ 'system'
* **property**: The 'property' managed by the mode processor
<BR>⚬ 'network'
* **values**: The event triggers for listeners in the mode processor
<BR>⚬ {&lt;error&gt;: "bad_server_ip"}

### -> Notification Manager
> `{<mode_action>:dict, <text>:str, <priority>:int, 'alert_type': alert_type}`

* **mode_action**: The action triggered when clicking on a notification 
<BR>⚬ 'system'
* **text**: The 'property' managed by the mode processor
<BR>⚬ 'network'
* **priority**: The event triggers for listeners in the mode processor
<BR>⚬ {&lt;error&gt;: "bad_server_ip"}
* **alert_type**: The event triggers for listeners in the mode processor
<BR>⚬ {&lt;error&gt;: "bad_server_ip"}

### -> Notification Manager -> mode_action