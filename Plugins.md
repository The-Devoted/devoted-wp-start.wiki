Plugins are managed with [Composer](https://getcomposer.org/). See [Using Composer](https://github.com/The-Devoted/devoted-wp-start/wiki/Using-Composer) in this wiki for details.

Where possible, we prefer to rely on WordPress's native functionality before reaching for a plugin. This keeps updates simpler, reduces dependency conflicts, and provides a more secure environment.

Currently, the Starter Kit inits with the following plugins:

### Installed plugins

| Plugin | Slug | Purpose | Notes |
|---|---|---|---|
| Yoast SEO | `wordpress-seo` | SEO metadata, sitemaps, and content analysis. | |
| Duplicate Post | `duplicate-post` | Duplicate posts and pages from the admin list/editor. | |
| Admin Menu Editor | `admin-menu-editor` | Customize and reorganize the wp-admin menu. | |
| Converter for Media | `webp-converter-for-media` | Converts uploaded images to WebP/AVIF. | Can be removed if the client purchases Smush Pro. |
| Complianz GDPR | `complianz-gdpr` | Cookie/consent banner and privacy policy compliance. | |
| Google Site Kit | `google-site-kit` | Connects Google Search Console, Analytics, and other Google tools. | Can connect with Yoast |
| The Icon Block | `icon-block` | Adds an icon block with a large built-in icon library. | Distinct from the native core icon block, which is disabled in `functions.php`. |
| Accessibility Checker | `accessibility-checker` | Scans content for accessibility issues in the editor. | |
| Smush | `wp-smushit` | Image compression/optimization. | |
| FileBird | `filebird` | Folder organization for the Media Library. | |
| Melapress Login Security | `melapress-login-security` | Login hardening (lockouts, 2FA, login logging). | |
| Fluent SMTP | `fluent-smtp` | Configures outbound mail delivery via SMTP/API. | See [Sending Emails with Fluent SMTP](https://github.com/The-Devoted/devoted-wp-start/wiki/Sending-Emails-with-Fluent-SMTP) |