tmscli is a command line tool for configuring themis, I do not recommend configuring and managing redis by hand, the command line tool has all the commands needed for administrating and managing the redis server for Themis.

## Overview

**With tmscli you can**

- Create, view, modify and delete several policies with custom attributes
- Create, view, modify and delete groups that belongs to one or more policies
- Create, view, modify and delete pool of servers
- Create, modify and delete action headers
- Create, view, modify and delete features
- Create, view, modify metadata
- Search keys by wildcard
- Delete keys by wildcard
- Flush a redis server
- Resync the global configuration on runtime
- Configure a remote redis from your local machine
- List in json format

### Policies - Examples

```
# Add a new policy with default attributes, this will match all messages sent and received
$ tmscli -a --policy mypolicy Source any Destination any

# Add a new policy with one custom attribute
$ tmscli -a --policy mycustompolicy Source any Destination any JailBy Sender+

# View policies
$ tmscli -g --policy mycustompolicy mypolicy
# OR
$ tmscli -g --policy all

# Modify policy 
$ tmscli -m --policy mycustompolicy JailBy SASLUsername JailAction block

# Delete policies
$ tmscli -d --policy mycustompolicy mypolicy
```