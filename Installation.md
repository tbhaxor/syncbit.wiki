The tool is built in golang, so there no barrier for staging (the host where you will execute this script). All you need is golang 1.16 on your system and install it with the `go get` command

```shell
go get -u github.com/tbhaxor/syncbit
```

On your source/destination servers you must have the following requirements

1. OpenSSH Server
2. `zip` and `unzip` commands

**Note** It currently Linux servers only. Support for the windows server is in the roadmap and will be available soon.
