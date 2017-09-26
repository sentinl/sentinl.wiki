# SENTINL Troubleshooting
This page offers some common problem-solution pairs, dedicated to both new and existing users.

W.I.P - Make sure you also check the [SENTINL FAQ](https://github.com/sirensolutions/sentinl/wiki/SENTINL-FAQ)

----------
### Debug Sentinl
Please ensure you have the following options in kibana.yml:
```
# Enables you specify a file where Kibi stores log output.
logging.dest: stdout

# Set the value of this setting to true to suppress all logging output.
logging.silent: false

# Set the value of this setting to true to suppress all logging output other than error messages.
logging.quiet: false

# Set the value of this setting to true to log all events, including system usage information
# and all requests.
logging.verbose: true
``` 
For example, correct stdout (from Kibana start till watcher execution) is https://github.com/sirensolutions/sentinl/wiki/Kibana-5.5.2---Sentinl-example-stdout-log
Notice, all messages which have `Sentinl` in its status are messages related to Sentinl. 

----------
### No alert emails
Basic config, kibana.yml:
```
logging.verbose: true
sentinl:
  settings:
    email:
      active: true
      host: beast-cave
      ssl: false
    report:
      active: true
      tmp_path: /tmp/
```
Check your server using some email client, for example `mailx`:
```
mailx -S smtp=<smtp-server-address> -r <from-address> -s <subject> -v <to-address> < body.txt
```  
----------

 