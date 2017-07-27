**Draft**

Authentication options.

```
sentinl:
  settings:
    authentication:
      enabled: true
      mode: 'basic'  # for now only 'basic' mode exists
      https: true,
      admin_username: sentinl
      admin_password: password
      user_index 'sentinl_users'  # index where watcher user/password saved
      user_type: 'user'
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'  # put path to .pem, to verify HTTPS certificate
      encryption: # this used to encrypt wather password
        algorythm: 'aes256', # [a list of algorithms](https://gist.github.com/SergeyBondarenko/f7200b20e34c5e7a4fc4f0234549e2bb#file-a-list-of-node-js-crypto-lib-algorithms)
        password: '3zTvzrVC61jmV54rIYu1545x4TlY'
```