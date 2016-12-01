#### SENTINL Example Config
Custom SENTINL settings can be stored and loaded from: ```/etc/sentinl.json```

```json
{
  "es": {
    "timefield":	"@timestamp",
    "default_index":	"watcher",
    "type": 		"watch",
    "alarm_index":	"watcher_alarms"
  },
  "kaae": {
    	"history": 	20,
     	"results":    	50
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
	   "username":	"SENTINL",
	   "hook":	"https://hooks.slack.com/services/<token>", 
	   "channel":	"#kibi",
	   "active": 	false
	},
	"report" : {
	   "tmp_path" : "/tmp/",
	   "active": 	false
	}
  }
}

```