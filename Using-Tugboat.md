You can use [Tugboat](https://www.tugboatqa.com/) to create individual temporary development environments for each branch of your project. This is incredibly handy for testing small changes without needed deployment to a development server. You can share Tugboat's preview links with stakeholders for approval, or use for internal review.

## Setting Up Tugboat

- Create the project within our Tugboat Dashboard.
- In the project settings, create necessary environment variables (see tugboat's config.yml).
- If using ACF Pro, create an environment variable to authenticate it (see below)
- Copy the project's staging environment ssh key and add to the server's authorized_keys.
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