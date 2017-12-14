Sentinl supports authentication via [Search Guard](https://github.com/floragunncom/search-guard). There are several options available.

**Kibana**

1. Authenticate Sentinl via single user - `sg_kibana_server`. Look this [example.](https://github.com/sirensolutions/sentinl/wiki/Sentinl-in-Kibana-Searchguard-5.5.2-demo)

**Siren Platform (former Kibi)**

2. Authenticate Sentinl via single user - default `sentinl` from Access Controll app. For example, default kibi.yml
```
# Access Control configuration
kibi_access_control:
  enabled: true
  cookie:
    password: "12345678123456781234567812345678"
  admin_role: kibiadmin
  sentinl:
    elasticsearch:
      username: sentinl
      password: password
...
```

**Kibana or Siren Platform**

Also, there is a possibility to create multiple credentials and assign these credentials to watchers, one credential per watcher. It is called impersonation. The credentials should be created in Search Guard and the required permissions should be assigned.

Then, put the following configuration inside kibana.yml
```
sentinl:
  settings:
    authentication:
      enabled: true 
      mode: 'basic'  # for now only 'basic' mode exists
      https: true,
      admin_username: 'sentinl'  # user to execute system level operations
      admin_sha: '6859a748bc07b49ae761f5734db66848' 
      user_index 'sentinl_users'  # index where watcher user/password saved
      user_type: 'user' 
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'  # put path to .pem, to verify HTTPS certificate
      encryption: # this used to encrypt wather password
        algorithm: 'aes256',
        key: 'b9726b04608ac48ecb0b6918214ade54'
        iv_length: 16
```
```
sentinl:
  settings:
    authentication:
      enabled: true 
      mode: 'basic'
      https: true
      admin_username: 'sentinl'
      admin_sha: '6859a748bc07b49ae761f5734db66848' 
      user_index: 'sentinl_users'
      user_type: 'user' 
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'
      encryption:
        algorithm: 'aes256'
        key: 'b9726b04608ac48ecb0b6918214ade54'
        iv_length: 16
```

! Create **admin_sha** string using `sentinl/scripts/encryptPassword.js` script. Inside the script, variable `plainTextPassword`, replace 'admin' with your password.

Finally, the credentials are inserted into `username` and `password` input fields in the General tab of the watcher UI editor. Note, these fields are visible only when the impersonation authentication type is `enabled: true`. 