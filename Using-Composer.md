TODO: Add more details to this later. For now, roughly documenting the steps while implementing on MDH.

### Prepare Docker for Composer

In `docker-compose.yml` build:

```yml
build:
      context: wordpress
      args:
            wpimage: ${DOCKER_WORDPRESS_IMAGE}
```

Then create the context file `/wordpress/DOCKERFILE`, add the following after getting the baes image:

```yml
# Install Composer from Docker image and update it.
COPY --from=composer/composer:latest-bin /composer /usr/bin/composer
RUN composer self-update
```

### Init Composer within the WordPress Docker Container

Once the container is running, open a shell into it:

`docker exec -it wordpress sh`

Once in the container shell, run:

`composer init`

Follow the prompts:

- Name the project, ie `the-devoted/project-name`
- Description (write a brief description of your project
- Author: your name or skip
- Minimum Stability: stable (or whatever your project requires)
- Package Type: choose one that fits your project
- License: match the project's license, use [SPDX License List](https://spdx.org/licenses/) for codes
- Skip interactive setup of all dependencies and PSR-4 autoload mapping

