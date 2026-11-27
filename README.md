# RethinkDB for TOS 7

This package runs RethinkDB 2.4.4 as a standalone JSON document database with ReQL queries and changefeeds.

1. Install the package for your NAS architecture and start it in App Center.
2. Open a Docker Manager terminal for `rethinkdb`. Read the `initial-password` value in `/data/.tos-rethinkdb.conf`. It is the first login password for `admin`.
3. Connect a RethinkDB driver to the NAS on TCP port `19287`. Use the administrator account to create your databases, tables, and application users. Give application users only the permissions they need.

Use the driver endpoint on a trusted private network. Configure driver TLS before routing it across an untrusted network. The admin password used by RethinkDB lives in the database after initialization. If you change it through ReQL, use that new password for future connections.

The app data directory contains the private initialization configuration and the database. Back up the required state before uninstalling or upgrading. This deployment runs a single node.

[Privacy policy](PRIVACY.md) · [Drivers and client libraries](https://rethinkdb.com/docs/install-drivers/) · [User permissions](https://rethinkdb.com/docs/permissions-and-accounts/)
