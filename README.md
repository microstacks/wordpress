<!-- Copyright 2026 Infranet Technologies, PBC; Author: Ashish Thakwani
SPDX-License-Identifier: BUSL-1.1
Change Date: Four years after first public distribution of this version under BUSL-1.1.
Change License: MPL-2.0 (see LICENSE). -->

# WordPress and MySQL

WordPress runs as the root component and connects to MySQL at `127.0.0.1:3306`.

This repository is a [Microstacks Block Stack](https://github.com/microstacks/stack).
Use a [Shell](https://github.com/microstacks/shell) build with GitHub deployment
support; the published alpha.1 binary does not include it.

## Deploy

```sh
stack deploy github.com/microstacks/wordpress
stack ps -r wordpress.microstacks.local
```

Visit [wordpress.microstacks.local](http://wordpress.microstacks.local/). Open the site and complete WordPress setup. The database credentials are for this local demo only.

To start a second instance of WordPress without scaling MySQL:

```sh
stack scale wordpress.microstacks.local/
stack snap wordpress.microstacks.local/2
```

## Deploy on Multiple Nodes

Use the same Block Stack on an existing Docker Swarm with at least one worker.
Run the following from the manager, replacing the sample worker name and
Docker API endpoint with values from your trusted management network:

```sh
docker node update \
  --label-add com.microstacks.runtime.docker.endpoint=tcp://10.45.0.2:2375 \
  worker-1
```

Stage the Vector Map without starting its vectors. Snap the router and
WordPress to the manager (the default), and snap MySQL to the worker:

```sh
stack deploy --stage github.com/microstacks/wordpress wordpress-multi.microstacks.local
stack snap wordpress-multi.microstacks.local
stack snap wordpress-multi.microstacks.local/mysql/1 worker-1
stack snap wordpress-multi.microstacks.local/1
stack ps -r wordpress-multi.microstacks.local
```

Check the `NODE` column to confirm placement, then open
[wordpress-multi.microstacks.local](http://wordpress-multi.microstacks.local/).
WordPress still reaches MySQL at `127.0.0.1:3306` without a configuration change.

## Clean Up

Remove the single-node deployment:

```sh
stack kill -r wordpress.microstacks.local
```

Or remove the multi-node deployment:

```sh
stack kill -r wordpress-multi.microstacks.local
```
