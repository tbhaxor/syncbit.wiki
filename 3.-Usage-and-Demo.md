After installing, you will get the `syncbit` command in the environment path. 

All you need is to write a YAML file and pass it to the application.

The search order for the config file is
1. OS environment key `SYNCBIT_CONFIG`
2. CLI first argument
3. User prompt

The sample YAML file I will be using is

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

After you have the config file ready, simply run the following command

```bash
# for Linux / MacOS users
SYNCBIT_CONFIG=config.yaml syncbit

# For Linux / MacOS / Windows users
syncbit config.yaml
```

## Demo Video

Click the image below &dArr;

[![](https://cdn.loom.com/sessions/thumbnails/08d221dfd3984e0dbd53bac4d6ec5170-00001.gif)](https://www.loom.com/share/08d221dfd3984e0dbd53bac4d6ec5170)
