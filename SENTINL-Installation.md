## SentiNL Installation

### Requirements
* Kibana 4.5+

## Snapshot Plugin Install
```
/opt/kibana/bin/kibana plugin --install sentinl -u https://github.com/sirensolutions/sentinl/releases/download/snapshot/sentinl-latest.tar.gz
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