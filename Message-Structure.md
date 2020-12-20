## Server Messages
> `dictionary = {<type>, <property>, <values = {<attribute = parameters>}> }`

_example_: `msg = {"type": "state", "property": "users", "values": {"count": 1}}`

## Client Messages (Internal)
### -> Router
> `{<type>:str, <property>:str, <values>:dict}`

* **type**: 'system'
* **property**: 'network'
* **values**: dict
<BR>⚬ {"error": "bad_server_ip"}

### -> Notification Manager
`{<mode_action>:dict, <text>:str, <priority>:int, 'alert': alert_type}`

