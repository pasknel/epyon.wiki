# Sonarqube

The `epyon sonarqube` command can be used to interact with a Sonarqube server.

```
$ epyon sonarqube -h

Interact with Sonarqube API

Usage:
  epyon sonarqube [flags]
  epyon sonarqube [command]

Available Commands:
  download-projects Download Sonarqube Projects
  list-issues       List Sonarqube Issues
  list-projects     List Sonarqube Projects
  list-users        List Sonarqube Users
  spray             Sonarqube Password Spray

Flags:
  -h, --help              help for sonarqube
  -p, --password string   Password
  -s, --server string     Server address
  -t, --token string      Token
  -u, --user string       Username

Global Flags:
  -P, --proxy-pass string     Proxy Password
  -X, --proxy-server string   Proxy Server
  -U, --proxy-user string     Proxy User
  -K, --ssl-insecure          SSL Insecure (default true)
  -V, --verbose               Verbose

Use "epyon sonarqube [command] --help" for more information about a command.
```

## Authentication

### Authenticating with username/password

The `-u` and `-p` flags can be used to set the username and password for authentication.

### Authenticating with token

Sonarqube API token can be specified with the `-t` flag.

## Listing projects

```
epyon sonarqube list-projects -s http://SERVER:PORT
```

## Download projects

```
epyon sonarqube download-projects -s http://SERVER:PORT
```

## Listing issues

```
epyon sonarqube list-issues -s http://SERVER:PORT
```

## Listing users

```
epyon sonarqube list-users -s http://SERVER:PORT
```