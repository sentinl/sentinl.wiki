## SentiNL Installation

### Requirements
* Kibana 4.5+

## Snapshot Plugin Install

Browse to our [releases](https://github.com/sirensolutions/sentinl/releases) and choose the relevant version, ie: ```tag-4.6.4-4``` to use for installing the plugin:

```
/opt/kibana/bin/kibana plugin --install sentinl -u https://github.com/sirensolutions/sentinl/releases/download/tag-4.6.4-4/sentinl.zip
```

## Dev Plugin Install
```
git clone https://github.com/sirensolutions/sentinl
cd sentinl && npm install && npm run package
/opt/kibana/bin/kibana plugin --install sentinl -u file://`pwd`/sentinl-latest.tar.gz
```

## Dev Plugin Remove
```
/opt/kibana/bin/kibana plugin -r sentinl
```

----------

NEXT: Proceed with [configuration](https://github.com/elasticfence/kaae/wiki/SENTINL-Config-Example)