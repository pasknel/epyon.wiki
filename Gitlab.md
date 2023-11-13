# Gitlab

The `epyon gitlab` command can be used to interact with a Gitlab server.

```
$ epyon gitlab -h
Options for Gitlab Interaction

Usage:
  epyon gitlab [flags]
  epyon gitlab [command]

Available Commands:
  backdoor-token     Create backdoor token (Needs admin privs)
  download-projects  Download Gitlab Projects
  get-outputs        Get Outputs from CI/CD Jobs
  list-groups        List Gitlab Groups
  list-groups-vars   List Groups Variables
  list-instance-vars List Instance Variables
  list-projects      List Gitlab Projects
  list-snippets      List snippets
  list-users         List Gitlab Users
  list-vars          List Projects Variables
  spray              Password Spray
  whoami             Display info about the current user

Flags:
  -h, --help              help for gitlab
  -p, --password string   Password
  -s, --server string     Server Address
  -t, --token string      Access Token
  -u, --user string       Username

Global Flags:
  -P, --proxy-pass string     Proxy Password
  -X, --proxy-server string   Proxy Server
  -U, --proxy-user string     Proxy User
  -S, --socks-server string   SOCKS5 Server (ip:port)
  -K, --ssl-insecure          SSL Insecure (default true)
  -V, --verbose               Verbose

Use "epyon gitlab [command] --help" for more information about a command.
```

## Authentication

### Authenticating with username/password

The `-u` and `-p` flags can be used to set the username and password for authentication.

### Authenticating with token

Gitlab API token can be specified with the `-t` flag.

## Get info about the current user

```
$ epyon gitlab whoami -s https://SERVER -t TOKEN
```

## Listing projects

```
$ epyon gitlab list-projects -s https://SERVER -t TOKEN
```

## Download projects

```
$ epyon gitlab download-projects -s https://SERVER -t TOKEN
```

## Listing users

```
$ epyon gitlab list-users -s https://SERVER -t TOKEN
```

## Listing groups

```
$ epyon gitlab list-groups -s https://SERVER -t TOKEN
```

## Listing project variables

This command requires project privileges (owner/administrator)

```
$ epyon gitlab list-vars -s https://SERVER -t TOKEN
```

## Listing groups variables

```
$ epyon gitlab list-groups-vars -s https://SERVER -t TOKEN
```

## Listing instance variables

This command requires administrator privileges

```
$ epyon gitlab list-instance-vars -s https://SERVER -t TOKEN
```

## Download outputs from CI/CD jobs

```
$ epyon gitlab get-outputs -s https://SERVER -t TOKEN
```