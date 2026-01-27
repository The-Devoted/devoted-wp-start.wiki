![Logo on Textured 600](https://github.com/user-attachments/assets/447ae2fa-3b73-4c60-9528-98bf221c47da)

### Starting a new Devoted WordPress project?

# Start here 👋 

These docs are a work in progress.

- Env Template [details](https://www.getfishtank.com/insights/best-practices-for-committing-env-files-to-version-control)
- Use generator for DB password in ^

## WP Admin / DB settings for startup

- Change Permalinks to Post Name
- Disallow comments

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
- Copy the project's ssh key and add to the server's authorized_keys.
- Ensure Tugboat can comment on pull requests [instructions](https://docs.tugboatqa.com/building-a-preview/share-a-preview/auto-share-url/)