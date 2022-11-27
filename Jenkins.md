# Jenkins

The `epyon jenkins` command can be used to interact with a Jenkins server.

```
$ epyon jenkins -h
Options for Jenkins Interaction

Usage:
  epyon jenkins [flags]
  epyon jenkins [command]

Available Commands:
  download-artifacts Download artifacts from builds
  get-outputs        Get output from latest builds
  list-jobs          List Jenkins jobs
  list-users         List Jenkins users

Flags:
  -h, --help              help for jenkins
  -p, --password string   Password
  -s, --server string     Server Address
  -t, --token string      Access Token
  -u, --user string       Username

Global Flags:
  -P, --proxy-pass string     Proxy Password
  -X, --proxy-server string   Proxy Server
  -U, --proxy-user string     Proxy User
  -K, --ssl-insecure          SSL Insecure (default true)
  -V, --verbose               Verbose

Use "epyon jenkins [command] --help" for more information about a command.
```

## Authentication

### Authenticating with username/password

The `-u` and `-p` flags can be used to set the username and password for authentication.

### Authenticating with token

Jenkins API token can be specified with the `-t` flag.

## Listing users

```
$ epyon jenkins list-users -s http://SERVER
```

## Listing jobs

```
$ epyon jenkins list-jobs -s http://SERVER
```

## Download outputs from builds

```
$ epyon jenkins get-outputs -s http://SERVER
```

## Download artifacts from builds

```
$ epyon jenkins download-artifacts -s http://SERVER
```