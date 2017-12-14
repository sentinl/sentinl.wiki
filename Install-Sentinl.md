There are two modes for Sentinl install

# User mode
1. Look at the [Sentinl releases](https://github.com/sirensolutions/sentinl/releases), find a release which matches your Kibana version, find .zip package which matches Kibana subversion and copy its URL. For example
https://github.com/sirensolutions/sentinl/releases/download/tag-5.6.2/sentinl-v5.6.5.zip

2. Install Sentinl 
```
./bin/kibana-plugin install https://github.com/sirensolutions/sentinl/releases/download/tag-5.6.2/sentinl-v5.6.5.zip
```
3. Go in Kibana `cd kibana`
4. Start Kibana `./bin/kibana`

# Developer mode

1. Clone Sentinl repo `git clone https://github.com/sirensolutions/sentinl.git`
2. Go in Sentinl folder `cd sentinl` 
3. Look at the available branches `git branch`
4. Find a branch which matches your Kibana version, for example `branch-5.6`
5. Checkout inside this branch `git checkout branch-5.6`
6. Install Sentinl and live sync code changes `gulp dev --kibanahomepath=/path/to/kibana`
7. Open a new terminal, bash session etc.
8. Go in Kibana `cd kibana`
9. Start Kibana `npm start`