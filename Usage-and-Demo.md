After installing, you will get `syncbit` command in the environment path. 

All you need is to write a yaml file and pass it to the application.

Search order for config file is
1. OS environment key `SYNCBIT_CONFIG`
2. CLI first argument
3. User prompt

The sample yaml file I will be using is

```yaml
settings:
   verbose: false
   colors: true

adaptors:
    - name: Server1
      user: root
      host: 139.59.95.245
      pass: /home/terabyte/.ssh/id_rsa
    - name: Server2
      user: root
      host: 139.59.84.19
      pass: /home/terabyte/.ssh/id_rsa

files:
  - src:
      path: "/root/my-website"
      adaptor: Server1
    dest:
      path: "/opt/my-website"
      adaptor: Server2
```