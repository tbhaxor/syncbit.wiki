I am glad you came to this page. I need your help in maintaining this application and adding more cool features. In this, you will know about the project structure (which I never find in popular repos) and contribution guidelines.

## Project Structure

```
.
|____utils
| |____general.go
| |____config.go
|____main.go
|____go.sum
|____go.mod
|____README.MD
|____LICENSE
|____.gitignore
```

The main executor function is in [main.go](https://github.com/tbhaxor/syncbit/blob/main/main.go#L133). Which then executes [HandleTransfer](https://github.com/tbhaxor/syncbit/blob/main/main.go#L14) function in same file. This is the heart of the application and will perform all the tasks required to transfer the website

Utilities for parsing and validating config files can be found in [utils/config.go](https://github.com/tbhaxor/syncbit/blob/main/utils/config.go) and general helpers like connecting to SSH or disconnecting from it can be found in [utils/general.go](https://github.com/tbhaxor/syncbit/blob/main/utils/general.go)

Struct type for the config files can be found [utils/config.go](https://github.com/tbhaxor/syncbit/blob/main/utils/config.go#L92)

I have added the comments where required. In case you don't get anything, feel free to open a help issue for it