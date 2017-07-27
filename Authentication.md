**Draft**

Since Sentinl v5 there is `authentication` option. Use it to authenticate watchers if authentication required by Elasticsearch. Every watcher can have a separate user/password to access certain indexes. Every watcher password is encrypted. The level of access should be defined by Elasticsearch access control plugin, for example [Search Guard](https://github.com/floragunncom/search-guard).

Authentication options in `kibana/config/kibana.yml`:
```
sentinl:
  settings:
    authentication:
      enabled: true  # required 
      mode: 'basic'  # required; for now only 'basic' mode exists
      https: true,
      admin_username: sentinl  # required; user to execute system level operations
      admin_password: password  # required
      user_index 'sentinl_users'  # required; index where watcher user/password saved
      user_type: 'user'  # required
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'  # put path to .pem, to verify HTTPS certificate
      encryption: # required; this used to encrypt wather password
        algorithm: 'aes256',
        password: '3zTvzrVC61jmV54rIYu1545x4TlY'
```
The username and password to authenticate a single watcher should be defined in the watcher editor, tab General. These fields are one-way only, it means that you can define values but don't see them. 