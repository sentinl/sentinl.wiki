## KaaE Installation

### Requirements
* Kibana 4.5+

## Snapshot Plugin Install
```
/opt/kibana/bin/kibana plugin --install kaae -u https://github.com/elasticfence/kaae/releases/download/snapshot/kaae-latest.tar.gz
```

## Dev Plugin Install
```
git clone https://github.com/elasticfence/kaae
cd kaae && npm install && npm run package
/opt/kibana/bin/kibana plugin --install kaae -u file://`pwd`/kaae-latest.tar.gz
```

## Dev Plugin Remove
```
/opt/kibana/bin/kibana plugin -r kaae
```