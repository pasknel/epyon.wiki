# Docker Registry and Nexus

The `epyon registry` command can be used to interact with Docker registry and Sonatype Nexus.

```
$ epyon registry -h

Interact with Docker Registry

Usage:
  epyon registry [flags]
  epyon registry [command]

Available Commands:
  download-images Download Container Images
  history         Get Command History
  list-images     List Container Images
  list-tags       List Image Tags

Flags:
  -h, --help              help for registry
  -i, --image string      Image Name
  -p, --password string   Password
  -s, --server string     Server Address
  -u, --user string       Username

Global Flags:
  -P, --proxy-pass string     Proxy Password
  -X, --proxy-server string   Proxy Server
  -U, --proxy-user string     Proxy User
  -K, --ssl-insecure          SSL Insecure (default true)
  -V, --verbose               Verbose

Use "epyon registry [command] --help" for more information about a command.
```

## Authentication

The `-u` and `-p` flags can be used to set the username and password for authentication (if required by the server).

## Listing images

```
$ epyon registry list-images -s http://SERVER:PORT
```

## Listing image tags

```
$ epyon registry list-tags -s http://SERVER:PORT
```

## Download image contents

This will download the contents from **all** images (and tags)

```
$ epyon registry download-images -s http://SERVER:PORT
```

The '--latest' flag can be used to download only the latest version of each image

```
$ epyon registry download-images -s http://SERVER:PORT --latest
```

## Download image command history (Dockerfile)

```
$ epyon registry history -s http://SERVER:PORT
```