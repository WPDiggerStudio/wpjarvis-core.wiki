This guide will walk you through installing and configuring **wpjarvis-core** in your WordPress plugin development environment.

## ✅ System Requirements

Before installing, make sure your development environment meets the following requirements:

| Requirement       | Minimum Version       |
|-------------------|------------------------|
| PHP               | ^8.0                   |
| Composer          | Latest                 |
| WordPress         | 6.0+                   |
| WP-CLI (Optional) | ^2.11.0                |
| MySQL             | 5.7+ or MariaDB 10.3+  |

## 📦 Install via Composer

You can install the core package into any plugin using Composer:

```bash
composer require wpjarvis/core
```

> _**Note:** This installs the core library, not a WordPress plugin on its own._

## 🔧 Recommended Folder Structure

If you’re building a plugin from scratch, you can follow a Laravel-like layout:

```
my-plugin/
├── app/                # Your plugin logic (controllers, models, etc.)
├── config/             # Config files
├── database/           # Migrations and seeders
├── public/             # Assets
├── resources/          # Views (Blade templates)
├── routes/             # Route definitions
├── wpjarvis/           # Bootstrapped plugin kernel
├── composer.json
└── wpjarvis.php        # Main plugin bootstrap
```

You can use the [WPJarvis scaffold tool](https://github.com/WPDiggerStudio/WPJarvis) to generate this layout automatically.

## 🌱 Environment Setup

WPJarvis Core uses **phpdotenv** to load environment variables.  
Create a `.env` file in your plugin root:

```dotenv
APP_ENV=local
APP_DEBUG=true
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=wp_local
DB_USERNAME=root
DB_PASSWORD=
```

Make sure `.env` is loaded in your `Plugin.php` or `Application.php` class using:

```php
Dotenv\Dotenv::createImmutable(__DIR__)->load();
```

## 🧪 Optional: Enable WP-CLI Integration

If you're using WP-CLI in your dev workflow, WPJarvis can register custom commands:

```bash
wp jarvis:make-controller UserController
wp jarvis:make-model User
```

To use these, install WP-CLI globally or as a dev dependency:

```bash
composer require --dev wp-cli/wp-cli
```

## ✅ Test the Setup

To confirm the framework is installed correctly:

1. Load WordPress in your browser.
2. Dump or log something in a service provider:
   ```php
   Log::info('Jarvis booted!');
   ```
3. Or run the test suite:
   ```bash
   composer test
   ```

## 🧭 Next Steps

You're now ready to explore the framework further:

- [Service Providers](https://github.com/WPDiggerStudio/wpjarvis-core/wiki/Service-Providers)
- [Routing](https://github.com/WPDiggerStudio/wpjarvis-core/wiki/Routing)
- [Application Lifecycle](https://github.com/WPDiggerStudio/wpjarvis-core/wiki/Application-Lifecycle)
