# github

The `epyon github` command can be used to interact with Github.

```
$ ./epyon github -h

Options for Github

Usage:
  epyon github [flags]
  epyon github [command]

Available Commands:
  download-org-projects Download Organization Projects
  download-projects     Download Projects
  get-artifacts         Get artifacts from workflows runs
  get-logs              Get logs from workflows runs
  list-org-members      List Organization Members
  list-org-repos        List Organization Repositories
  list-org-workflows    List Organization Workflows
  list-orgs             List organizations the user is a member of
  list-repo-secrets     List Repositories Secrets
  list-repos            List Repositories
  list-user-teams       List User Teams
  list-workflows        List Workflows
  whoami                Get information about the current user

Flags:
  -h, --help           help for github
  -t, --token string   Access Token

Global Flags:
  -P, --proxy-pass string     Proxy Password
  -X, --proxy-server string   Proxy Server
  -U, --proxy-user string     Proxy User
  -K, --ssl-insecure          SSL Insecure (default true)
  -V, --verbose               Verbose

Use "epyon github [command] --help" for more information about a command.

```

## Authentication

### Authenticating with token

Github API token can be specified with the `-t` flag.

## Get info about the current user

`epyon github whoami -s https://SERVER -t TOKEN`

## View list of teams the user belong to

`epyon github list-user-teams -s https://SERVER -t TOKEN`

## View list of organizations the user is a member of

`epyon github list-orgs -s https://SERVER -t TOKEN`

## Listing user repositories

`epyon github list-repos -s https://SERVER -t TOKEN`

## View list of repositories from a specific organization

`epyon github list-org-repos -s https://SERVER -t TOKEN -o ORGANIZATION`

## View list of members from a specific organization

`epyon github list-org-members -s https://SERVER -t TOKEN -o ORGANIZATION`

## Download user repositories

`epyon github download-projects -s https://SERVER -t TOKEN`

## Download repositories from a specific organization

`epyon github download-org-projects -s https://SERVER -t TOKEN -o ORGANIZATION`

## Download logs (outputs) from workflow runs

`epyon github get-logs -s https://SERVER -t TOKEN`

## Download artifacts from workflow runs

`epyon github get-artifacts -s https://SERVER -t TOKEN`

## View list of workflows from a specific organization

`epyon github list-org-workflows -s https://SERVER -t TOKEN -o ORGANIZATION`

## View list of secrets from repositories

This command requires owner/admin privileges

`epyon github list-repo-secrets `