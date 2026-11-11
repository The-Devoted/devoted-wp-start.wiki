## Development Environment and Technologies

This project uses a [Docker](https://www.docker.com) development environment.
Using `docker compose` we create the following technology stack:

| Component | Software | Image or Source* |
|---|---|---|
| CMS | [WordPress](https://wordpress.org) | [Official WP Docker Images](https://hub.docker.com/_/wordpress) |
| Database | [MariaDB](https://mariadb.org) | [Official MariaDB Docker Images](https://hub.docker.com/_/mariadb) |
| Database GUI | [phpMyAdmin](https://www.phpmyadmin.net) | [Official phpMyAdmin Docker Images](https://hub.docker.com/_/phpmyadmin) |
| Package Management | [Composer](https://getcomposer.org/) | [Composer Docker Images](https://hub.docker.com/r/composer/composer): same as official but with faster releases |
| CLI | [WP-CLI](https://wp-cli.org/) | [Official WordPress CLI Docker Image](https://hub.docker.com/_/wordpress) |
| JavaScript Environment | [Node.js](https://nodejs.org/en) | [Official Node Docker Image](https://hub.docker.com/_/node) |

*Specific versions or tags for Docker images are configured via [environment variables]().*

## Running Docker

To start the environment in detached mode, run

```sh
docker compose up -d
```

Changes to `docker-compose.yml`, the `wordpress/Dockerfile`, or the `DOCKER_*` image variables require a rebuild:

```sh
docker compose down
docker compose build --no-cache
docker compose up -d --force-recreate
```

Once running, the following services are available:

| Service | URL |
|---|---|
| WordPress site | [http://localhost:8000](http://localhost:8000) |
| phpMyAdmin | [http://localhost:8080](http://localhost:8080) |

