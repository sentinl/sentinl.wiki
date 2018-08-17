## SENTINL Experiments
This section documents new and experimental features until included in the official documentation.

##### Requirements
Experiments are only available on the latest 6.2+ builds and releases and cannot be backported.

### Index

* [Timelion](#timelion-watcher)
* [Wizard Editor](#sentinl-wizard)

------------

### TIMELION WATCHERS
Did you know you could use SENTINL to execute Timelion _(and Kable)_ queries to generate Alerts? That's right all of Timelion's math functions at your fingertips, with just a few adjustments to handle the format until mature.
#### Timelion Output
Timelion speaks `seriesList` internally. This is the data structure our Watchers will received back:
```
{
        "type": "seriesList",
        "list": [
          {
            "data": [ [timestamp, value] ],
            "type": "series",
            "fit": "nearest",
            "label": "spike",
            
          }
        ]
      }
```

#### Example Watcher
Here's a reasonably complex Timelion Watcher for SENTINL to use as reference.

From the Top down:
* Trigger: run this watcher every 5 minutes
* Input: execute a timelion expression, filtering out values < 100
* Condition: check if timelion returned any timeseries
* Transform: compress the timeseries and keep non-null values only + a counter
* Action: send an email out using `mustache` against the generated payload
```
{
  "trigger": {
    "schedule": {
      "later": "every 5 minutes"
    }
  },
  "input": {
    "search": {
      "timelion": {
        "sheet": [
          ".es(index=hep-*, timefield=@timestamp,q='measurement_name:something', metric=avg:something.counter).derivative().if(lt,100,null).label(spike)"
        ],
        "time": {
          "from": "now-5m",
          "interval": "auto",
          "mode": "quick",
          "timezone": "Europe/Berlin",
          "to": "now"
        }
      }
    }
  },
  "condition": {
    "script": {
      "comment": "check if any results were returned by our expression",
      "script": "payload.sheet[0].list[0].data.length >= 0"
    }
  },
  "transform": {
    "script": {
      "comment": "reduce results and omit nulls",
      "script": "payload.sheet[0].list[0].data = payload.sheet[0].list[0].data.filter(function(point) { return point[1] != null; }); payload.stats.resCount = payload.sheet[0].list[0].data.length"
    }
  },
  "actions": {
    "email_alarm_6fdebd1b-2afe-4e87-971c-a3fe2df3e77a": {
      "name": "email alarm",
      "throttle_period": "1s",
      "email": {
        "to": "",
        "from": "",
        "stateless": false,
        "subject": "timelion results",
        "priority": "high",
        "body": "number of results: {{payload.stats.resCount}}"
      }
    }
  },
  "disable": true,
  "report": false,
  "title": "watcher_timelion",
  "save_payload": true,
  "spy": false,
  "impersonate": false
}
```

Our Timelion watcher should be generated and ready for execution:
![image](https://user-images.githubusercontent.com/1423657/44280601-8873a400-a255-11e8-8bae-2aa7d4e59fed.png)

Execute it and play with the results! Feedback is incredibly useful to maximize the potential of this feature.

------------

### SENTINL WIZARD
The latest builds of SENTINL provide users with a Wizard to easily generate Alerts from timeseries:
![image](https://user-images.githubusercontent.com/1423657/44280910-6e869100-a256-11e8-8c45-c56e53e8feba.png)


