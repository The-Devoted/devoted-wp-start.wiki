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
  - `wordpress/DOCKERFILE` if you want to change software versions or keep starter themes.
  - `composer.json`
  - `wp-content/themes/devoted/style.css`
- Create local files not stored in the repository:
  - `.env`, see [Environment Variables]()
  - `auth.json` if using paid plugins such as ACF Pro, see [Using Composer]()
- Start the development environment, see [Startup with Docker]() below.
- Navigate to the site in a browser and complete the WP install process.
- Once the site is up and running, make the following settings changes:
  - Change Permalinks to Post Name.
  - Disallow comments (unless your site will use them, of course).


### Environment Variables

[Background: Best Practices Around Committing .env Files to Version Control](https://www.getfishtank.com/insights/best-practices-for-committing-env-files-to-version-control)

- You can use the Env Template `.env.template` to create a `.env` file for your project.
- The `.env` file is ignored in `gitignore`, as it should not be committed to version control.
- You may need to recreate `.env` on hosting or staging environments.
- Use a generator to create a secure database password for your project.

## Adding Plugins

```
# Plugin
$ docker exec wordpress composer require wpackagist-plugin/slug_of_plugin

# Theme
$ docker exec wordpress composer require wpackagist-theme/slug_of_theme
```

### Composer Auth

An `auth.json` file must be created for plugins that require authorization (for example, ACF Pro). This file is ignored by git since it contains auth keys. It must be recreated on any environment that runs the site.

### Existing Plugins

The project requires the following plugins via composer.

- [ ] Convert this list to a table, separate the docs links.

- [Advanced Custom Fields Pro](https://www.advancedcustomfields.com/pro/)
- [Smush](https://wordpress.org/plugins/wp-smushit/): Image Compression Tool
- [Filebird](https://wordpress.org/plugins/filebird/) | [Docs](https://ninjateam.gitbook.io/filebird): Media Library Organizer
- [Melapress Login Security](https://melapress.com/wordpress-login-security/): allows enforcement of login rules
- [Rank Math](https://rankmath.com/): SEO tool

To use ACF Pro, you must first purchase a license key.

## Tugboat

- Create the project within Tugboat.
- In the project settings, create necessary environment variables (see tugboat's config.yml).
- If using ACF Pro, create an environment variable to authenticate it (see below)
- Copy the project's ssh key and add to the server's authorized_keys.
- Ensure Tugboat can comment on pull requests [instructions](https://docs.tugboatqa.com/building-a-preview/share-a-preview/auto-share-url/)
- Define a base preview from a branch that will be persistent for a while, ie a `Development Release` branch or similar.

### Authenticate ACF Pro in the Tugboat Preview Environment

If using ACF Pro, you must add an environment variable to authenticate it. On our local and server environments, we authenticate ACF via an `auth.json` file. We can't create files within the Tugboat preview, and this file is omitted from the repo for security reasons.

To give the Tugboat preview the ability to install ACF Pro, create an environment variable `COMPOSER_AUTH` in the repository settings with the following value (in json format):
```json
{"http-basic": {"connect.advancedcustomfields.com": {"username": "your_ACF_license_here","password": "https://subdomain.example.com"}}}
```
Background:

- [Details from ACF, correct variable format](https://www.advancedcustomfields.com/resources/installing-acf-pro-with-composer/#build-systems-and-environment-variables)
- [Composer Auth Docs](https://getcomposer.org/doc/articles/authentication-for-private-packages.md#authentication-using-the-composer-auth-environment-variable)
- [Composer Auth Config](https://getcomposer.org/doc/06-config.md#http-basic): this example omits the `http-basic` part of the var, which is required. See ACF's example above.

### Tugboat Preview Actions

<img width="995" height="375" alt="Screenshot 2026-01-31 at 5 45 56 PM" src="https://github.com/user-attachments/assets/7eacb991-59c7-4432-9ebc-7a7f7da889d7" />

Items in each preview's `Actions` menu sound very similar and are easy to confuse. [Details in Tugboat docs](https://docs.tugboatqa.com/building-a-preview/preview-deep-dive/how-previews-work/#the-build-process-explained)

| Item | Action |
|---|---|
| Rebuild | Tears down the entire environment and rebuilds from scratch. Use after making changes to the project's Tugboat config. |
| Refresh | Pulls new changes from the repo/branch. Typically this happens whenever updates are pushed, but if you're pushing changes and not seeing them reflected in the preview, try refreshing. |
| Reset | Dumps any changes made within the preview. A quick way to toss out any database changes or updates made within the preview itself, and return it to its clean, just-built state. |
