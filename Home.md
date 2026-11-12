![Logo on Textured 600](https://github.com/user-attachments/assets/447ae2fa-3b73-4c60-9528-98bf221c47da)

# WordPress Starter Kit

Start here 👋 when developing a new Devoted WordPress project.

## Table of Contents

- [Getting Started Guide](#getting-started-guide)

### Environment and Devops Guides

- [Environment Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Environment-Variables)
- [Docker Environment](https://github.com/The-Devoted/devoted-wp-start/wiki/Docker-Environment)
- [Local Environment Utility](https://github.com/The-Devoted/devoted-wp-start/wiki/Local-Environment-Utility)
- [Using Composer](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Composer)
- [Using Tugboat](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Tugboat)
- [End-to-End Testing](https://github.com/The-Devoted/devoted-wp-start/wiki/End%E2%80%90to%E2%80%90End-Testing)
- [Sending Emails with Fluent SMTP](https://github.com/The-Devoted/devoted-wp-start/wiki/Sending-Emails-with-Fluent-SMTP)
- [Deployment](https://github.com/The-Devoted/devoted-wp-start/wiki/Deployment)

### WordPress Development

- [Plugins](https://github.com/The-Devoted/devoted-wp-start/wiki/Plugins)
- [Changed WordPress Defaults](https://github.com/The-Devoted/devoted-wp-start/wiki/Changed-WordPress-Defaults)
- [Custom Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Custom-Variables)
- [Custom Content Scaffolding](https://github.com/The-Devoted/devoted-wp-start/wiki/Custom-Content-Scaffolding): custom fields, taxonomies, options pages, etc.

#### Theme Features

- [Templates & Parts](https://github.com/The-Devoted/devoted-wp-start/wiki/Templates-&-Parts)
- [Navigation](https://github.com/The-Devoted/devoted-wp-start/wiki/Navigation)
- [Custom Blocks](https://github.com/The-Devoted/devoted-wp-start/wiki/Custom-Blocks)
- [Patterns]()

### Documentation, Training, and Handoff

- [Training Topics](https://github.com/The-Devoted/devoted-wp-start/wiki/Training-Topics)

## Project Components & Dependencies

The Starter Kit uses the following tools and dependencies:

| Component | Software | Documentation |
|---|---|---|
| CMS | [WordPress](https://wordpress.org) | [WP Docs](https://wordpress.org/documentation/) [Learn WP Lessons](https://learn.wordpress.org/) |
| Database | [MariaDB](https://mariadb.org) | [MariaDB Docs](https://mariadb.org/documentation/) |
| Database GUI | [phpMyAdmin](https://www.phpmyadmin.net) | [phpMyAdmin Docs](https://www.phpmyadmin.net/docs/) |
| Package Management | [Composer](https://getcomposer.org/) | [Composer Docs](https://getcomposer.org/doc/) [WPackagist](https://wpackagist.org/) |
| CLI | [WP-CLI](https://wp-cli.org/) | [Available Commands](https://developer.wordpress.org/cli/commands/) |
| JavaScript Environment | [Node.js](https://nodejs.org/en) | [Node Docs](https://nodejs.org/docs/latest/api/) [NPM Docs](https://docs.npmjs.com/) |
| Local Environment Utility | `db_utils.sh` | [DB Utility Wiki Page](https://github.com/The-Devoted/devoted-wp-start/wiki/Local-Environment-Utility) |
| End to End Testing | [Playwright](https://playwright.dev) | [Playwright Docs](https://playwright.dev/docs/intro) |
| Remote Testing Previews | [Tugboat](https://www.tugboatqa.com/) | [Tugboat Docs](https://docs.tugboatqa.com/) |
| WordPress Plugins | See [Plugins](https://github.com/The-Devoted/devoted-wp-start/wiki/Plugins) for a complete list. | |

_The guides in this wiki are not meant to replace documentation for these tools._ Please see each component's docs for usage details and available commands.

---

## Getting Started Guide

### 0. Kickoff

See [Development Checklists and Guides](https://github.com/The-Devoted/development-checklists) for general website project kickoff tasks. Import tasks to your project as needed.

### 1. Setup Hosting

If you need to create a hosting environment for your project, use the [Staging Droplet setup guide](https://github.com/The-Devoted/development-checklists/blob/main/guides/create-dev-server.md).

### 2. Clone the Starter Kit

Clone this starter kit to begin a new WordPress project.

### 3. Replace Boilerplate

Replace boilerplate values with those relevant to your project in:
  - `.env.template` (you'll use this to create `.env`).
  - `docker-compose.yml` (although most values here come from `.env`).
  - `wordpress/DOCKERFILE` if you want to keep starter themes.
  - `composer.json`
  - `wp-content/themes/devoted/style.css`

### 4. Create Necessary Local Files

Create local files not stored in the repository:
  - `.env`, see [Environment Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Environment-Variables)
    - **Use a password generator to create a secure database password for your project.**
  - `auth.json` if using paid plugins such as ACF Pro, see [Using Composer](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Composer).

### 5. Start Docker

Start the [Docker Environment](https://github.com/The-Devoted/devoted-wp-start/wiki/Docker-Environment) in detached mode:

```sh
docker compose up -d
```

### 6. Init WordPress

Two install options:

- Navigate to the site in a browser and complete the WP install process via the 5-minute-install setup tool.
- Init with WP-CLI:

```sh
   docker exec -u www-data wordpress wp core install \
     --url=http://localhost:8000 \
     --title="Your Site's Name" \
     --admin_user=firstnamelastname \
     --admin_password=generate_a_password \
     --admin_email=you@example.com
   ```

### 7. WP Database Settings

Once the site is up and running, make the following settings changes:

- Change Permalinks to Post Name.
- Disallow comments (unless your site will use them, of course).
- Make any necessary adjustments to [Theme Settings]().

### 8. Setup Testing Environment

Setup preview builds with Tugboat, if needed. See [Using Tugboat](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Tugboat).

-----


## CSS Class Prefix

Where possible, the Devoted Theme leverages WordPress's core functionality and native blocks. In cases where this is not possible and custom styles are required, we prefix classes with `.dvo--`. This prefix helps developers identify the source of changes. This prefix is **not** currently used for block variants.
