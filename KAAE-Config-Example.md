#### KAAE Example Config
KaaE configuration is still in development!<br>
Current settings can be configured/restored on each execution in ```/opt/kibana/installedPlugins/kaae/kaae.json```

```json
{
  "es": {
    "timefield":	"@timestamp",
    "default_index":	"watcher",
    "type": 		"watch",
    "alarm_index":	"watcher_alarms"
  },
  "kaae": {
    	"history": 	10
  },
  "settings" : {
	"email" : {
	   "user":	"username", 
	   "password":	"password", 
	   "host":	"smtp.server.com", 
	   "ssl":	true,
	   "active":	false
	},
	"slack" : {
	   "username":	"KAAE",
	   "hook":	"https://hooks.slack.com/services/<token>", 
	   "channel":	"#kaae",
	   "active": 	false
	}
  }
}

```