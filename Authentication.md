**Draft**

Authentication options.

```
sentinl:
  settings:
    authentication:
      enabled: true
      mode: 'basic'
      https: true,
      admin_username: sentinl
      admin_password: password
      user_index 'sentinl_users'
      user_type: 'user'
      verify_certificate: false
      path_to_pem: '/home/kibi/.pem/sentinl.pem'
      encryption:
        algorythm: 'aes256',
        password: '3zTvzr3p67VC61jmV54rIYu1545x4TlY'
```