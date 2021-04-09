Syncbit solely depends on the configuration file, no prompt asks for a password or other details. To keep things simple, I have used [YAML](https://yaml.org/) syntax. 

If I were to choose between YAML / JSON for writing configurations, I would choose YAML for sure. It is damn easy to learn and write. Anyone with mere knowledge of computer science terms like arrays or objects can write YAML files.

## Complete YAML File Example

In this, you will see the complete YAML file with the comments (in YAML it starts with the `#` symbol)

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
    post-backup:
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
        - some command to run in /root/test1 before zipping the source directory
      post-backup:
        - some command to run in /root/test1 after zipping the source directory
      pre-download:
        - some command to run in /root/test1 before downloading the zip file from the source directory to staging
      post-download:
        - some command to run in /root/test1 after downloading the zip file from the source directory to staging
    dest:
      path: "/root/test2"
      adaptor: Server1
      pre-upload:
        - some command to run in the /root/test2 before uploading the zip file from the staging to the destination server
      post-upload:
        - some command to run in the /root/test2 after uploading the zip file from the staging to the destination server
      pre-restore:
        - some command to run in the /root/test2 before unzipping the zip file at the destination directory
      post-restore:
        - some command to run in the /root/test2 before unzipping the zip file at the destination directory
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

Naming an adaptor is useful as it will be used to reference the connection in the files array. You can write any name but it should be unique, repeating this name might cause issues on the server. I am **NOT** validating this in the application.

#### Adaptors.[].Host

`propery` **adaptors.[].host**

`type` **String**

`expected value` **Hostname or IP address of the server**

Use any either hostname (for example, mysite.com or mypc) or an IP address to locate the server.

#### Adaptors.[].Pass

`propery` **adaptors.[].pass**

`type` **String**

`expected value` **SSH private key or the password**

Use either the password or private key to authenticate your ssh account. It looks for the key file, if not exists then treat the value as a password.

If there is no password, you must set this property **empty**

#### Adaptors.[].User

`propery` **adaptors.[].user**

`type` **String**

`expected value` **Username of the remote system to login as**

`default` **root**

#### Adaptors.[].Port

`propery` **adaptors.[].port**

`type` **Integer**

`expected value` **Port number of SSH service**

`default` **22**

Sometimes sysadmins use a different port for running SSH service to prevent attacks on the default SSH port. Enter the port of SSH if it's not 22.

### Global

`property` **global**

`type` **Object**

It is the namespace to hold all the global configurations for the file transfers

#### Global.Hooks

`property` **global.hooks**

`type` **Object**

Global hooks are the set of commands executed before for each file transfer scoped hooks on specific events. This will be executed in the **home directory** of the remote SSH server.

The scripts are executed before and after the following events:
1. Backup: zipping source directory
2. Download: downloading the zipped file to the staging server
3. Upload: uploading the zipped file from staging to destination server's temporary directory
4. Restore: unzipping the file in the temporary directory of the destination server to the target destination path

##### Global.Hooks.PreBackup

`property` **global.hooks.pre-backup**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **before zipping** the source directory

##### Global.Hooks.PostBackup

`property` **global.hooks.post-backup**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **after zipping** the source directory

##### Global.Hooks.PreDownload

`property` **global.hooks.pre-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **before downloading** the zipped file in the source directory to the temp directory of the staging

##### Global.Hooks.PostDownload

`property` **global.hooks.post-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **after downloading** the zipped file in the source directory to the temp directory of the staging

##### Global.Hooks.PostDownload

`property` **global.hooks.post-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **after downloading** the zipped file in the source directory to the temp directory of the staging

##### Global.Hooks.PreUpload

`property` **global.hooks.pre-upload**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **before uploading** the zipped file from the temporary directory of staging to the temporary directory (`/tmp`) of the destination server

##### Global.Hooks.PostUpload

`property` **global.hooks.post-upload**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **after uploading** the zipped file from the temporary directory of staging to the temporary directory (`/tmp`) of the destination server

##### Global.Hooks.PreRestore

`property` **global.hooks.pre-restore**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **before unzipping** the file from the temporary directory of the destination server to the target  directory of the destination server

##### Global.Hooks.PostRestore

`property` **global.hooks.post-restore**

`type` **[]String**

`expected value` **List of commands to be executed sequentially** 

Commands listed in this hook will be executed **after unzipping** the file from the temporary directory of the destination server to the target  directory of the destination server

### Files

`property` **files**

`type` **[]Object**

List of all the source and destination directories other information like adaptor name and hooks

#### File.[].Src

`property` **files.[].src**

`type` **[]Object**

Contains information about source directory to be backed up and transferred

##### File.[].Src.Path


`property` **files.[].src.path**

`type` **String**

`expected value` **Source path to be transferred**

##### File.[].Src.Adaptor

`property` **files.[].src.adaptor**

`type` **String**

`expected value` **Name of the adaptor from [adaptors](#adaptors)**

##### File.[].Src.PreBackup

`property` **files.[].src.pre-backup**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **before zipping** the source directory and **IN THE SOURCE DIRECTORY**

##### File.[].Src.PostBackup

`property` **files.[].src.post-backup**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **after zipping** the source directory and **IN THE SOURCE DIRECTORY**

##### File.[].Src.PreDownload

`property` **files.[].src.pre-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **before downloading** the zip to the local directory. This will be executed **IN THE SOURCE DIRECTORY** on remote

##### File.[].Src.PostDownload

`property` **files.[].src.post-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **after downloading** the zip to the local directory. This will be executed **IN THE SOURCE DIRECTORY** on remote

#### File.[].Dest

`property` **files.[].dest**

`type` **[]Object**

Contains information about destination directory where the source directory will be restored

##### File.[].Dest.Path

`property` **files.[].dest.path**

`type` **String**

`expected value` **Destination path where the zip will be restored**


##### File.[].Dest.Adaptor

`property` **files.[].src.adaptor**

`type` **String**

`expected value` **Name of the adaptor from [adaptors](#adaptors)**

##### File.[].Dest.PreUpload

`property` **files.[].src.pre-upload**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **before uploading** the zip from the local temp directory to the remotes' temp directory. This scoped hook will be executed in the **HOME DIRECTORY** of the destination server


##### File.[].Dest.PostUpload

`property` **files.[].dest.post-upload**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **after uploading** the zip from the local temp directory to the remotes' temp directory. This scoped hook will be executed in the **HOME DIRECTORY** of the destination server

##### File.[].Dest.PreRestore

`property` **files.[].src.pre-download**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **before restoring** the zip from the remotes' temp directory to the remotes' target directory. This scoped hook will be executed in the **HOME DIRECTORY** of the destination server

##### File.[].Src.PostRestore

`property` **files.[].dest.post-restore**

`type` **[]String**

`expected value` **List of commands to be executed sequentially**

Commands listed in this hook will be executed **after restoring** the zip from the remotes' temp directory to the remotes' target directory. This scoped hook will be executed in the **TARGET DIRECTORY** of the destination server

