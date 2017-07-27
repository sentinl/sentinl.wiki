**Draft**

Since Sentinl v5 there is `authentication` option. Use it to authenticate watchers if authentication required by Elasticsearch. Every watcher can have a separate user/password to access certain indexes. The level of access should be defined by Elasticsearch access control app, for example [Search Guard](https://github.com/floragunncom/search-guard).

Authentication options in `kibana/config/kibana.yml`:
```
sentinl:
  settings:
    authentication:
      enabled: true
      mode: 'basic'  # for now only 'basic' mode exists
      https: true,
      admin_username: sentinl  # user to execute system level operations
      admin_password: password
      user_index 'sentinl_users'  # index where watcher user/password saved
      user_type: 'user'
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'  # put path to .pem, to verify HTTPS certificate
      encryption: # this used to encrypt wather password
        algorithm: 'aes256',
        password: '3zTvzrVC61jmV54rIYu1545x4TlY'
```
The username and password to authenticate a single watcher should be defined in the watcher editor. These fields are one-way only, it means that you can define values but don't see them. 
file:///home/trex/Pictures/Screenshot%20from%202017-07-27%2011-56-37.png

Every watcher password is encrypted, [here is a list of available algorithms](https://gist.github.com/SergeyBondarenko/f7200b20e34c5e7a4fc4f0234549e2bb#file-a-list-of-node-js-crypto-lib-algorithms).