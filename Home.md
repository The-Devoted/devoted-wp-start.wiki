![Logo on Textured 600](https://github.com/user-attachments/assets/447ae2fa-3b73-4c60-9528-98bf221c47da)

# WordPress Starter Kit

Start here 👋 when developing a new Devoted WordPress project.

_These docs are a work in progress._

## Quick Start guide

- Clone this starter kit to begin a new WordPress project.
- If you need to create a hosting environment for your project, use the [Staging Droplet setup guide](https://github.com/The-Devoted/development-checklists/blob/main/guides/create-dev-server.md).
- See [Development Checklists and Guides](https://github.com/The-Devoted/development-checklists) for general website project kickoff tasks. Import tasks to your project as needed.
- Replace boilerplate values with those relevant to your project in:
  - `.env.template` (you'll use this to create `.env`) in the next step.
  - `docker-compose.yml` (although most values here come from `.env`).
  - `wordpress/DOCKERFILE` if you want to keep starter themes.
  - `composer.json`
  - `wp-content/themes/devoted/style.css`
- Create local files not stored in the repository:
  - `.env`, see [Environment Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Environment-Variables)
    - **Use a password generator to create a secure database password for your project.**
  - `auth.json` if using paid plugins such as ACF Pro, see [Using Composer](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Composer)
- Start the development environment: `docker compose up -d`
- Navigate to the site in a browser and complete the WP install process.
- Once the site is up and running, make the following settings changes:
  - Change Permalinks to Post Name.
  - Disallow comments (unless your site will use them, of course).
- Setup preview builds with Tugboat, if needed. See [Using Tugboat](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Tugboat)

-----

## Articles by Topic

### Environment and Devops Guides

- [Environment Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Environment-Variables)
- [Docker Environment]()
- [Using Composer](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Composer)
- [Using Tugboat](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Tugboat)
- [Sending Emails with Fluent SMTP](https://github.com/The-Devoted/devoted-wp-start/wiki/Sending-Emails-with-Fluent-SMTP)

### WordPress Development Topics

- [Changed WordPress Defaults](https://github.com/The-Devoted/devoted-wp-start/wiki/Changed-WordPress-Defaults)
- [Custom Variables](https://github.com/The-Devoted/devoted-wp-start/wiki/Custom-Variables)

### Theme Features

- [Templates & Parts](https://github.com/The-Devoted/devoted-wp-start/wiki/Templates-&-Parts)
- [Navigation](https://github.com/The-Devoted/devoted-wp-start/wiki/Navigation)
- [Patterns]()

### Documentation, Training, and Handoff

- [Training Topics](https://github.com/The-Devoted/devoted-wp-start/wiki/Training-Topics)

---

## CSS Class Prefix

Where possible, the Devoted Theme leverages WordPress's core functionality and native blocks. In cases where this is not possible and custom styles are required, we prefix classes with `.dvo--`. This prefix helps developers identify the source of changes. This prefix is **not** currently used for block variants.
