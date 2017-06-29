## SentiNL Installation

### Libraries to install
Debian, Ubuntu
```
sudo apt-get install libfontconfig libfreetype6
```
Centos
```
sudo yum install fontconfig freetype
```

## Kibana 4.x
#### Snapshot Plugin Install

Browse to our [releases](https://github.com/sirensolutions/sentinl/releases) and choose the relevant version, ie: ```tag-4.6.4-4``` to use for installing the plugin:

```
/opt/kibana/bin/kibana plugin --install sentinl -u https://github.com/sirensolutions/sentinl/releases/download/tag-4.6.4-4/sentinl.zip
```

#### Dev Plugin Install
```
git clone https://github.com/sirensolutions/sentinl
cd sentinl && npm install && npm run package
/opt/kibana/bin/kibana plugin --install sentinl -u file://`pwd`/sentinl-latest.tar.gz
```

--------------
## Kibana 5.x
#### Snapshot Plugin Install

Browse to our [releases](https://github.com/sirensolutions/sentinl/releases) and choose the relevant version, ie: ```tag-5.3.2``` to use for installing the plugin:

```
/usr/share/kibana/bin/kibana-plugin install https://github.com/sirensolutions/sentinl/releases/download/tag-5.3.2/sentinl.zip
```

#### Dev Plugin Install
```
git clone https://github.com/sirensolutions/sentinl
cd sentinl && npm install && gulp package
/usr/share/kibana/bin/kibana plugin --install sentinl -u file://`pwd`/target/gulp/sentinl.zip
```

----------

NEXT: Proceed with [configuration](https://github.com/elasticfence/kaae/wiki/SENTINL-Config-Example)