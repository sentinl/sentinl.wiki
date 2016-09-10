## Watcher Anatomy
KaaE watchers are modeled after Elasticsearch watchers and share the same configuration structure: 

### Watcher Structure
* Trigger
    * Schedule
  * Input
    * Search
  * Condition
    * Script
  * Transform
  * Action
    * Actions
   
[Full Example](https://github.com/elasticfence/kaae/wiki/KAAE-Watcher-Examples)

### Alarm Actions
Currently supported __"actions"__ for KaaE watchers:

   * Elasticsearch Index 
```json
  "elastic" : {
	   "priority" : "DEBUG",
	   "message" : "Avg {{payload.aggregations.avg.value}} measurements in 5 minutes"
	   }
```
   * Console 
```json
   "console" : {
	  "priority" : "DEBUG",
	  "message" : "Average {{payload.aggregations.avg.value}}"
	  }
```
   * Email/SMTP 
```json
"email" : {
	"to" : "root@localhost",
	   "from" : "kaae@localhost",
	   "subject" : "Alarm Title",
	   "priority" : "high",
	   "body" : "Series Alarm {{ payload._id}}: {{payload.hits.total}}",
	   "stateless" : false
	   }
```
   * webHook
```json
   "webhook" : {
	   "method" : "POST", 
	   "host" : "remote.server", 
	   "port" : 9200, 
	   "path": ":/{{payload.watcher_id}", 
	   "body" : "{{payload.watcher_id}}:{{payload.hits.total}}" 
	  }
```
   * Slack 
```json
  "slack" : {
	   "channel": '#<channel>',
	   "message" : "Series Alarm {{ payload._id}}: {{payload.hits.total}}",
	   "stateless" : false
	  }
```

<img src="http://i.imgur.com/abOO76s.png"> 