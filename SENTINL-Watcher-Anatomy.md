## Watcher Anatomy
SENTINL watchers are modeled after Elasticsearch watchers and share the same configuration structure: 

### Watcher Structure
* Trigger
    * Schedule
       * Later: [accepted formats](https://bunkat.github.io/later/parsers.html#text)
  * Input
    * Search
  * Condition
    * Script
  * Transform
    * Script
  * Action
    * Actions
   

### Watcher Example
```json
{
  "_index": "watcher",
  "_type": "watch",
  "_id": "new",
  "_source": {
    "trigger": {
      "schedule": {
        "later": "every 5 minutes"
      }
    },
    "input": {
      "search": {
        "request": {
          "index": [
            "<mos-{now/d}>",
            "<mos-{now/d-1d}>"
          ],
          "body": {}
        }
      }
    },
    "condition": {
      "script": {
        "script": "payload.hits.total > 100"
      }
    },
    "transform": {
      "script": {
        "script": "payload.hits.total += 100"
      }
    },
    "actions": {
      "email_admin": {
        "throttle_period": "15m",
        "email": {
          "to": "alarm@localhost",
          "subject": "SENTINL Alarm",
          "priority": "high",
          "body": "Found {{payload.hits.total}} Events"
        }
      },
      "slack_admin": {
        "throttle_period": "15m",
        "slack": {
          "channel": "#kibi",
          "message": "SENTINL Alert! Found {{payload.hits.total}} Events"
        }
      }
    }
  }
}
```

[More Examples](https://github.com/sirensolutions/sentinl/wiki/KAAE-Watcher-Examples)

