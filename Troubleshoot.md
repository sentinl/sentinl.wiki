# SENTINL Troubleshooting
This page offers some common problem-solution pairs, dedicated to both new and existing users.

W.I.P - Make sure you also check the [SENTINL FAQ](https://github.com/sirensolutions/sentinl/wiki/SENTINL-FAQ)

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

 