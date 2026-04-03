The Docker image used in this project does not support SMTP emails with PHP `sendmail` natively. This is an issue for our typical WordPress installations when sending new user invitations.

To easily handle the SMTP issue, we use the [Fluent SMTP](https://fluentsmtp.com/) plugin with [Mailgun](https://www.mailgun.com/) to handle emails.

There are Docker configurations that solve the SMTP issue, but these would need to be reconfigured for each individual site. Since this project is intended as a starter kit, we opt for the plugin solution since it is simple and can be easily deactivated after the site-in-development moves to its permanent hosting outside of our Docker environment.

More details on the SMTP issue within the Docker PHP image:

- https://github.com/docker-library/wordpress/issues/30
- https://github.com/docker-library/php/issues/135

Issue for this project regarding SMTP: https://github.com/The-Devoted/devoted-wp-start/issues/76