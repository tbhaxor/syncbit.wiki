Syncbit solely depends on the configuration file, there is no prompt that asks for a password or other details. To keep things simple, I have used [YAML](https://yaml.org/) syntax. 

If I were to choose between YAML / JSON for writing configurations, I would choose YAML for sure. It is damn easy to learn and write. Anyone with mere knowledge of computer science terms like arrays or objects can write YAML files.

## Complete YAML File Example

In this, you will see the complete YAML file with the comments (in YAML it starts with `#` symbol)

```YAML
settings:
  verbose: true
  colors: true

adaptors:
    - name: Server1
      user: root
      host: example.com
      pass: /home/example/.ssh/id_rsa

global:
  hooks:
    pre-backup:
      - some command to run before zipping the source directory
    post-backup
      - some command to run after zipping the source directory
    pre-download:
      - some command to run before downloading the zip file from the source directory to staging
    post-download:
      - some command to run after downloading the zip file from the source directory to staging
    pre-upload:
      - some command to run before uploading the zip file from the staging to the destination server
    post-upload:
      - some command to run after uploading the zip file from the staging to the destination server
    pre-restore:
      - some command to run before unzipping the zip file at the destination directory
    post-restore:
      - some command to run before unzipping the zip file at the destination directory
files:
  - src:
      path: "/root/test1"
      adaptor: Server1
      pre-backup:
        - some command to run before zipping the source directory
      post-backup
        - some command to run after zipping the source directory
      pre-download:
        - some command to run before downloading the zip file from the source directory to staging
      post-download:
        - some command to run after downloading the zip file from the source directory to staging
    dest:
      path: "/root/test2"
      adaptor: Server1
      pre-upload:
        - some command to run before uploading the zip file from the staging to the destination server
      post-upload:
        - some command to run after uploading the zip file from the staging to the destination server
      pre-restore:
        - some command to run before unzipping the zip file at the destination directory
      post-restore:
        - some command to run before unzipping the zip file at the destination directory
```

## Schema Explanation

### Settings

These are the settings the basic visual settings for the application

#### Settings.Verbose

`property` **settings.verbose**

`type` **Boolean**

`expected values` **_true_ or _false_**

`default` **false**

If this property is set to true, it will spit out more logs to the output. This is helpful for the project maintainer to debug the application in case you encounter any bug. Don't forget to upload debug logs while creating bug report issues

#### Settings.Colors

`property` **settings.colors**

`type` **Boolean**

`expected values` **_true_ or _false_**

`default` **false**

If this property is set to true, it will add colored logging.


### Adaptors

Adaptors are the connection pools. Rather than connecting to SSH sessions again and again before starting the transfer, the application will connect to all the adaptors at once and save the connection details so that they can be reused anytime in the application.

Also before ending, it will terminate all the SSH connections gracefully.

It accepts the array of object with the following details

#### Adaptors.[].Name

`propery` **adaptors.[].name**

`type` **String**

`expected value` **Any arbitrary yet unique name of the adaptor**

Naming an adaptor is useful as it will be used to reference the connection in the files array. You can write any name but it should be unique, repeating this name might cause issues on server. I am **NOT** validating this in the application.

#### Adaptors.[].Host

`propery` **adaptors.[].host**

`type` **String**

`expected value` **Hostname or IP address of the server**

Use any either host name (for example, mysite.com or mypc) or an IP address to locate the server.

#### Adaptors.[].Pass

#### Adaptors.[].User


