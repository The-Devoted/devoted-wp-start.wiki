The Starter Kit uses [Composer](https://getcomposer.org/) to manage WordPress plugins and dependencies.

## Existing Plugins

The project requires the following plugins via composer.

| Plugin | Purpose | Links |
|---|---|---|
| Advanced Custom Fields Pro* | Create complex custom fields and custom post types | [Website](https://www.advancedcustomfields.com/pro/) / [Docs](https://www.advancedcustomfields.com/resources/) |
| Smush | Image Compression Tool | [WP Plugin Directory](https://wordpress.org/plugins/wp-smushit/) / [Support](https://wordpress.org/support/plugin/wp-smushit/) |
| Filebird | Media Library Organizer | [WP Plugin Directory](https://wordpress.org/plugins/filebird/) / [Docs](https://ninjateam.gitbook.io/filebird) |
| Melapress Login Security | Allows enforcement of login rules | [Website](https://melapress.com/wordpress-login-security/) / [Docs](https://melapress.com/support/kb/category/login-security-plugin/) |
| Rank Math | SEO Tool | [Website](https://rankmath.com/) |

<i>*To use ACF Pro, you must first purchase a license key and authenticate using `auth.json`.</i>

## Adding Plugins

To require new plugins or themes, use the following commands to interface with Composer within the Docker WordPress container:

```shell
# Plugin
$ docker exec wordpress composer require wpackagist-plugin/slug_of_plugin:*

# Theme
$ docker exec wordpress composer require wpackagist-theme/slug_of_theme:*
```

The suffix `:*` pulls the latest version.

## Composer Install

You'll need to run `composer install` when making changes or during deployment actions.

To execute this within the Docker container run:

```shell
$ docker exec wordpress composer install
```

## Composer Auth `auth.json`

An `auth.json` file must be created for plugins that require authorization (for example, ACF Pro). This file is ignored by git since it contains auth keys. It must be recreated on any environment that runs the site. See [Requiring ACF Pro](#requiring-acf-pro) below.

# Installing Composer from Scratch

The Starter Kit has Composer already installed and ready to use. Should you need to recreate this environment from scratch, use the following steps to install Composer in an existing Docker environment:

### Prepare Docker for Composer

In `docker-compose.yml` build:

```yml
build:
  context: wordpress
  args:
    wpimage: ${DOCKER_WORDPRESS_IMAGE}
```

Then create the context file `/wordpress/DOCKERFILE`, add the following after getting the base image:

```yml
# Install Composer from Docker image and update it.
COPY --from=composer/composer:latest-bin /composer /usr/bin/composer
RUN composer self-update
```

Create a `composer.json` file at the project root, with the following starter config:

- Name: name of the project, ie `the-devoted/project-name`
- Description: write a brief description of your project
- Author: your name or omit
- Minimum Stability: stable (or whatever your project requires)
- Package Type: choose one that fits your project from library, project, metapackage, or composer-plugin
- License: match the project's license, use [SPDX License List](https://spdx.org/licenses/) for codes
- Composer access to the WPackagist repository

```json
{
    "name": "the-devoted/project_name",
    "description": "A short description of your project",
    "type": "project",
    "license": "GPL-3.0-or-later",
    "authors": [
        {
            "name": "Your Name"
        }
    ],
    "minimum-stability": "stable",
    "require": {},
    "repositories": [{
        "name": "wppackagist",
        "type": "composer",
        "url": "https://wpackagist.org"
    }]
}
```
Create a bind mount for `composer.json`. In `docker-compose.yml` add this item under `volumes`:

```yml
- type: bind
  source: ./composer.json
  target: /var/www/html/composer.json
```

### Composer Install within the WordPress Docker Container

Once the container is running, open a shell into it:

`docker exec -it wordpress sh`

Once in the container shell, run:

`composer install`

This will load the package repository and create a `composer.lock` file.

### Optional: configure where composer installs packages

Add at the top level of `composer.json`:

```json
"extra": {
  "installer-paths": {
    "wp-content/plugins/{$name}": [
      "type:wordpress-plugin"
    ],
    "wp-content/themes/{$name}": [
      "type:wordpress-theme"
    ],
    "wp-content/mu-plugins/{$name}": [
      "type:wordpress-muplugin"
    ]
  }
}
```

Ensure the `plugins/` directory is in `.gitignore`.

### Require Plugins

Remember to require packages **via the command line**, not by adding them in `composer.json` manually.

Inside the container shell, require plugins with `composer require`:

`composer require "wpackagist-plugin/name-of-plugin:*"`

`:*` pulls the latest version.

### Composer Cnstall

Re-run `composer install`:

- When requiring new things
- After making changes
- During deploy actions after pulling changes

Remember to execute it within the Docker container: `$ docker exec wordpress composer install`

### Requiring ACF Pro

https://www.advancedcustomfields.com/resources/installing-acf-pro-with-composer/

1. Ensure `auth.json` is added to `.gitignore`
1. Ensure `auth.json` is created manually on development environments
1. The first time you run `composer install` on a remote, you may need to use the interactive container shell to authenticate ACF when running `composer install`: `docker exec -it wordpress sh`

### Configuring Tugboat

Add Composer to Tugboat Config `.tugboat/config.yml` in the `update` step between defining the site's docroot and including our custom WP config:

```yml
update:

  # define docroot

  #  If you rarely modify your composer.json file, this line can be moved
  #  to the `init` phase to speed up refreshes and rebuilds that use base
  # previews.
  composer update --optimize-autoloader
  composer install --optimize-autoloader

  # include WP config
```
During development while many plugins are being added, it is likely wise to keep composer in the update step. Once development progresses and plugin installations have stabilized, `composer update` can be moved to the `init` phase (as explained in Tugboat's template comments).

#### Authenticate ACF Pro in the Tugboat Environment

To allow Tugboat to authenticate the ACF Pro plugin, add a `COMPOSER_AUTH` environment variable to the repository:

1. Go to Tugboat Dashboard
1. Open the repository for your project
1. Open `Repository Settings`
1. Scroll to `Environment Variables`, click `add`
1. Configure the name and value as shown below:

| Name | Value |
|---|---|
| `COMPOSER_AUTH` | `{"http-basic": {"connect.advancedcustomfields.com": {"username": "your_api_key","password": "your_full_site_url"}}}` |

<img width="607" height="739" alt="Screenshot 2026-03-06 at 9 47 10 AM" src="https://github.com/user-attachments/assets/0fcfe621-f4bc-4a3c-986a-e40f59937288" />

### Add to Deploy Actions

After pulling the latest copy of the repo & restarting Docker, your build step should execute:

`docker exec wordpress composer update`
