### The Lazy Way
Once KaaE is installed, download and import [this file](https://github.com/elasticfence/kaae/releases/download/snapshot/kaae_kibana4_dasbboard.json) in Kibana 4 

[ ```settings``` -> ```objects``` -> ```import``` ]

<img src="http://i.imgur.com/wgQnKms.png" />

##### KaaE Alerts Example
<img src="http://i.imgur.com/rIsCVgN.png" />


----

## Manual 

In order to display **KaaE** alarms in Kibana:

- Switch to ```Discover``` tab
- Create and Save a search table for ```watcher_alarms-*``` with any desired column
<img src="http://i.imgur.com/CbMZgVO.png" />

- Switch to ```Dashboard``` tab
- Add a new Search Widget using the ```Search``` tab and selecting the saved query
<img src="http://i.imgur.com/Iim8wrf.png" />