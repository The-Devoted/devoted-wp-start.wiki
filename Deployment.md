# Deployment

When commits are made to the `[main]` branch, changes are automatically deployed
to [devoted-wp-start.the-devoted.dev](https://devoted-wp-start.the-devoted.dev/).

The deployment action does the following:

1. Navigates to the repo directory.
2. Checks out the main branch and pulls.
3. Stops Docker, then rebuilds and restarts it in detached mode.
4. Runs a Composer update within the WordPress container `docker exec wordpress composer update`.
5. Rebuilds and runs the theme's npm dependencies within the WordPress container
   `docker exec wordpress sh -c "cd /var/www/html/wp-content/themes/devoted && npm ci && npm run build"`.
