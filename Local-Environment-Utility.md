# Local Environment Utility

`db_utils.sh` refreshes the local database and `wp-content/uploads` from the
Digital Ocean droplet, using wp-cli and `rsync` for assets.

To setup DB Utils:

1. **Set the required variables** in `.env` (see `.env.template`):
   `DO_DROPLET_HOST`, `DO_DROPLET_USERNAME`, `DOMAIN_NAME`, `REMOTE_APP_DIR`,
   `LOCAL_URL`.

2. **Add a deploy key.** The script looks for a private key at `./.ssh/deploy_key`
   in the repo root (git-ignored — never commit it). Generate one and add the
   public half to `~DO_DROPLET_USERNAME/.ssh/authorized_keys` on the droplet
   (e.g. via the DigitalOcean web console):

   ```sh
   ssh-keygen -t ed25519 -C "db_utils.sh deploy key" -f ./.ssh/deploy_key
   chmod 600 ./.ssh/deploy_key
   cat ./.ssh/deploy_key.pub   # paste this into authorized_keys on the droplet
   ```

## Running Utility Tasks

   ```sh
   bash db_utils.sh db_pull      # pull + import the remote database, rewrite URLs for local dev
   bash db_utils.sh assets_pull  # rsync wp-content/uploads from the remote server
   bash db_utils.sh dev          # both of the above, in order
   ```

   `db_pull` first has wp-cli write a timestamped backup to `backup_db/` in
   the droplet's home directory (outside the container, so it survives the
   container being rebuilt), then exports the remote DB with `wp db export`,
   streams it straight into the local container with `wp db import` (keeping
   a timestamped copy under `backups/db/` here too), then runs
   `wp search-replace` to swap the remote domain for `LOCAL_URL` — safe for
   PHP-serialized data, unlike a raw find/replace on the SQL dump.
