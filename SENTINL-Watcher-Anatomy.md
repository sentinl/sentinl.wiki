<img src="https://camo.githubusercontent.com/44ce03256400f1c096ab8e96a22e43508001939b/687474703a2f2f692e696d6775722e636f6d2f7334544b7062462e706e67" width="300"/>

## Watcher Anatomy
A SENTINL watcher is created using the following structure:

##### ➔ Trigger Schedule <br>
>     When and How to run the Watcher
##### ➔ Input Query  <br>
>     What Query or Join Query to Execute
##### ➔ Condition <br>
>     How to conditionally Analyze Response
##### ➔ Transform <br>
>     How to Adapt or Post-Process data
##### ➔ Actions  <br>
>     How to Notify users about this event


   
----------
### Trigger Schedule
The schedule defines a set of constraints that must be met to
execute a saved watcher. Any number of constraints can be
added to a single schedule, and multiple rules can be
combined to achieve complex intervals, programmed using
simple text expressions using the NodeJS later module.

![image](https://user-images.githubusercontent.com/1423657/30432066-cce5edf4-9960-11e7-8269-a3f696441308.png)

### Input Query
The input parameter is the key element of a watcher, and
defines a dynamic range index query feeding the circuit.
The input field accepts any standard Elasticsearch query
including server side scripts in supported languages and
fully supports the Siren Join capabilities out of the box.

```json

```

### Condition
The condition block is the “entry gate” into the processing
pipeline of a Watcher and determines its triggered status.
Condition can be as simple as a javascript function expecting a boolean condition, counter or as complex as an aggs climber. Complex conditions are provided as modules _(anomaly, range, etc)_

* On true condition, the pipeline will proceed further.
* On false condition, the pipeline will stop until its next invocation.

### Transform
The transform block is the wild member of the family and
can be used to inject simple or complex logic into the
pipeline before delivery to actions using pure javascript expressions.
From converting format types, through generating brand new
payload keys and interpolating data, transform is the way up.

The script expects a boolean condition to trigger actions.
A false condition can be forced to stop the execution.

### Actions
Actions are used to deliver any results obtained by a
Watcher to users, APIs or new documents in the cluster.
Multiple Actions and Groups can be defined for each.
Actions use the {{ mustache }} logic-less template syntax,
and work by iterating arrays and expanding tags in a
template using values provided in the response payload.

-------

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

