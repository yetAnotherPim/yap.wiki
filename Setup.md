## Configuration

### PHP configuration

YAP may require increased PHP limits, especially when working with product types that contain many fields, submitting large forms or uploading large files.

We recommend the following PHP settings:

```ini
max_input_vars = 5000
upload_max_filesize = 20M
post_max_size = 25M
```

- `max_input_vars`: The maximum number of input variables accepted in a single request. The default value is typically `1000`. We recommend at least `5000`.
- `upload_max_filesize`: The maximum size of an individual uploaded file.
- `post_max_size`: The maximum size of the entire POST request. This should be larger than `upload_max_filesize` to account for additional form data and multiple uploaded files.

You can configure these values in your PHP configuration (`php.ini`).

Make sure the settings also apply to the PHP runtime used by your web server (PHP-FPM or Apache), not just the CLI.

**Note:** The web server may have additional request-size limits. For example, when using Nginx, check the `client_max_body_size` directive and configure it accordingly.

## File Permissions

The following directories must be writable by the PHP application:

- `var/` – Symfony cache, logs and runtime data.
- `public/uploads/` – uploaded files.
- `public/assets/` – compiled and generated assets.

Make sure the user running PHP has the necessary write permissions for these directories.

**Web Server Configuration**

For configuring file permissions and setting up the correct permissions for the web server and CLI users, refer to the official [Symfony documentation: Configuring Permissions for Symfony Applications](https://symfony.com/doc/current/setup/file_permissions.html#configuring-permissions-for-symfony-applications).

Do not grant write permissions to the entire project directory. Source code, configuration files and dependencies should remain read-only for the web server.

## Setup for production

### 1. Get the source code

Clone the repository or create a new project using Composer:

**Option A: Clone the repository**
```bash
git clone git@github.com:yetAnotherPim/yap.git
cd yap
```

**Option B: Install via Composer**
```bash
composer create-project yet-another-pim/yap
cd yap
```

### 2. Configure the production environment

Set the environment variables for the installation:

```bash
export APP_ENV=prod
export APP_DEBUG=0
```

### 3. Install dependencies

Install Composer dependencies without development packages and optimize the autoloader:

```bash
composer install --no-dev --optimize-autoloader
```

### 4. Configure the application

Run the interactive setup wizard to configure the database connection and generate the required application secrets:

```bash
php bin/console yap:setup
```

### 5. Create and initialize the database

Create the configured database:

```bash
php bin/console doctrine:database:create --if-not-exists
```

Create tables:
```
php bin/console doctrine:schema:create
```

Apply the database migrations:

```bash
php bin/console doctrine:migrations:migrate --allow-no-migration
```

### 6. Generate the JWT key pair

Generate the private and public keys required for JWT authentication:

```bash
php bin/console lexik:jwt:generate-keypair --skip-if-exists
```

### 7. Create the first user

Create the initial administrator account:

```bash
php bin/console yap:user:create
```

### 8. Prepare the production environment

Compile the environment variables into `.env.local.php`:

```bash
composer dump-env prod
```

### 9. Compile frontend assets

Compile the AssetMapper assets for production:

```bash
php bin/console asset-map:compile
```

The application is now initialized and ready for further production configuration.Setup for production

## Background Workers

YAP uses Symfony Messenger to process asynchronous messages.

### Product updates (`product_update`)

The `product_update` transport processes product update messages asynchronously.

For production environments, configure a dedicated Messenger consumer for this transport using **Supervisor** or **Systemd**, as recommended by Symfony.

The consumer command is:

```bash
php /path/to/your/app/bin/console messenger:consume product_update --time-limit=3600
```

See the Symfony documentation for configuration examples:

- [Supervisor configuration](https://symfony.com/doc/current/messenger.html#messenger-supervisor)
- [Systemd configuration](https://symfony.com/doc/current/messenger.html#systemd-configuration)

**Alternative: JsConsumer plugin**

Instead of running a dedicated background worker, you can use the **JsConsumer** plugin to process product updates through a JavaScript consumer.

