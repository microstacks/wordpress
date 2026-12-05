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

## Clean Up

```sh
stack kill -r wordpress.microstacks.local
```
