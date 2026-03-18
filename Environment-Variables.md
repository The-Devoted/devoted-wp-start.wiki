## Using .env.template

You can use the Env Template .env.template to create a .env file for your project.

- Clone the .env.template file and rename it to .env
- The .env file is ignored in gitignore, as it should not be committed to version control.
  - [Background: Best Practices Around Committing .env Files to Version Control](https://www.getfishtank.com/insights/best-practices-for-committing-env-files-to-version-control)
- Replace the placeholder values with things relevant to your project.

The Starter Kit uses `.env` to define the following:

- Name of the Project
- Docker images to use:
  - WordPress / PHP / web server, typically selecting an [Official WordPress Image](https://hub.docker.com/_/wordpress)
  - Database software, the starter kit uses [MariaDB](https://hub.docker.com/_/mariadb)
  - Database GUI, the starter kit uses [PHPMyAdmin](https://hub.docker.com/_/phpmyadmin)
- WordPress Environment Settings:
  - Theme Name
  - Database name and credentials
    - **Use a password generator to create a secure database password for your project.**
  - `wp-config` settings (such as debug)
- Database Environment Settings:
  - Hostname
- Staging Server Information:
  - Host
  - Username
  - Domain

Once your `.env` is configured and working properly, you can delete `.env.template` from you project.

## Testing, Staging, and Hosting Environments

You will need to recreate .env on other environments for testing, staging, or hosting. Create a new blank `.env` file on your environment and paste the contents of your local `.env`. Make environmental adjustments if needed.

### Using with Tugboat

If you are using Tugboat for testing, you can create environment variables in your repository settings.

Tugboat dashboard > Your repository > Repository Settings > scroll to Environment Variables: 

<img width="969" height="572" alt="Screenshot 2026-03-18 at 4 53 05 PM" src="https://github.com/user-attachments/assets/c64061cb-7c6f-4325-89c5-d972d3be9cc4" />


