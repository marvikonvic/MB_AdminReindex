# MB_AdminReindex

![MB_AdminReindex - Reindex from Magento 2 Admin](docs/images/admin-reindex-banner-en.png)

[![Version](https://img.shields.io/badge/version-1.0.2-0A66C2.svg)](docs/changelog.md)
[![Magento](https://img.shields.io/badge/Magento-2.4.9%20tested-EE672F.svg?logo=magento&logoColor=white)](docs/test-reports/compatibility.md)
[![PHP](https://img.shields.io/badge/PHP-8.1--8.5-777BB4.svg?logo=php&logoColor=white)](composer.json)
[![License](https://img.shields.io/badge/license-GPL--3.0--only-2EA44F.svg)](LICENSE)

[Srpski](README.sr.md) · **English**

Run reindexing from Magento Admin. The module adds **Reindex** and **Reindex ALL** to **System → Tools → Index Management** so administrators can refresh catalog and search indexes from the Admin panel.

## Table of contents

1. [Overview](#mb_adminreindex)
2. [What's new](#2-whats-new)
3. [Key features, tech stack, prerequisites and compatibility](#3-key-features-tech-stack-prerequisites-and-compatibility)
   - [3.1 Why is the module useful for Magento administrators?](#31-why-is-the-module-useful-for-magento-administrators)
   - [Key features](#key-features)
   - [Tech stack](#tech-stack)
   - [Prerequisites](#prerequisites)
   - [Compatibility](#compatibility)
4. [Installation](#4-installation)
   - [Install with Composer](#install-with-composer)
   - [Manual installation](#manual-installation)
5. [Updating](#5-updating)
6. [Removing](#6-removing)
7. [Usage](#7-usage)
   - [First-time setup](#first-time-setup)
   - [Reindexing behavior](#reindexing-behavior)
8. [Configuration](#8-configuration)
9. [Demo and screenshots](#9-demo-and-screenshots)
   - [Demo](#demo)
   - [Screenshots](#screenshots)
10. [Download](#10-download)
11. [Documentation](#11-documentation)
12. [License](#12-license)

## 2. What's new

The `main` branch now accepts PHP 8.4 and 8.5 in its Composer requirements. The package metadata still identifies it as `1.0.2`. [Version history](docs/changelog.md)

## 3. Key features, tech stack, prerequisites and compatibility

### 3.1 Why is the module useful for Magento administrators?

When catalog or search data needs an immediate refresh, an administrator with **Index Management** permission can start reindexing and see the result on the same screen.

### Key features

- **Reindex** processes the selected indexers and their Magento dependencies.
- **Reindex ALL** processes every configured indexer without selecting rows.
- Magento Admin displays messages for successful, skipped and failed indexers.

### Tech stack

PHP and the Magento Indexer API handle reindexing. Magento Admin layout XML and RequireJS add the grid actions. Composer handles package distribution.

### Prerequisites

- A running Magento 2 installation and access to its command line for installation.
- A PHP version supported by your Magento release. The package accepts PHP 8.1–8.5.
- Composer for a Composer installation, or Git / a ZIP archive for a manual installation.

### Compatibility

| Magento Open Source | Tested PHP versions |
| --- | --- |
| 2.4.7-p3 | 8.1, 8.2, 8.3 |
| 2.4.9 | 8.5.4 |

See the [compatibility report](docs/test-reports/compatibility.md) for the scope of previous checks, including the isolated Composer check on PHP 8.4.

## 4. Installation

Choose one installation method. Run Magento and Composer commands from the Magento project root.

### Install with Composer

Add the GitHub repository to the Magento project's Composer configuration and install the package from `main`.

```bash
composer config repositories.mb-admin-reindex vcs https://github.com/marvikonvic/MB_AdminReindex.git
composer require marvikonvic/module-admin-reindex:dev-main
```

### Manual installation

Clone the repository directly into the module path in your Magento project.

```bash
git clone https://github.com/marvikonvic/MB_AdminReindex.git app/code/MB/AdminReindex
```

If you use the [ZIP archive](#10-download), extract its contents into `app/code/MB/AdminReindex/` so that `registration.php` is directly inside that directory.

### Enable the module

After installing the module, run:

```bash
bin/magento module:enable MB_AdminReindex
bin/magento setup:upgrade
bin/magento cache:clean
```

In production mode, run DI compilation and rebuild Admin static assets as part of your normal deployment process.

## 5. Updating

For a Composer installation, update the package from the Magento project root.

```bash
composer update marvikonvic/module-admin-reindex
```

For a manual installation, replace the contents of `app/code/MB/AdminReindex/` with the updated module files. If you installed the module with `git clone`, run `git -C app/code/MB/AdminReindex pull --ff-only`.

After updating, run `bin/magento setup:upgrade` and `bin/magento cache:clean`. For production, follow your normal process for DI compilation and Admin static assets.

## 6. Removing

Disable the module first.

```bash
bin/magento module:disable MB_AdminReindex
```

For a Composer installation, run `composer remove marvikonvic/module-admin-reindex`. For a manual installation, move `app/code/MB/AdminReindex/` outside the Magento project. Then run `bin/magento setup:upgrade` and `bin/magento cache:clean`. For production, follow your normal process for DI compilation and Admin static assets.

## 7. Usage

### First-time setup

Full Access administrators already have access. For a restricted Admin role, grant **System → Tools → Index Management** in the role resources.

### Reindexing behavior

In **System → Tools → Index Management**, select rows and choose **Reindex**, or choose **Reindex ALL** without selecting rows. Confirm the action and check the messages above the grid.

The module follows indexer dependencies, skips indexers that are already working, and continues after an individual indexer fails. Reindexing runs within the web request. If a large catalog could exceed PHP or web server timeouts, use the Magento CLI:

```bash
bin/magento indexer:reindex
```

## 8. Configuration

The module uses the existing Magento **Index Management** ACL permission (`Magento_Indexer::index`) to control access to its actions.

## 9. Demo and screenshots

### Demo

[Open the Stagento demo Admin](https://demo.stagento.com/admin_hooi9oz/)

### Screenshots

![Reindex and Reindex ALL in the Magento Admin Index Management grid](docs/screenshots/index-management-actions.png)

## 10. Download

[Download the ZIP archive for main](https://github.com/marvikonvic/MB_AdminReindex/archive/refs/heads/main.zip).

## 11. Documentation

- [Technical documentation and staging checklist](docs/technical-documentation.md)
- [Version history](docs/changelog.md)
- [Compatibility test report](docs/test-reports/compatibility.md)

## 12. License

[GNU General Public License v3.0 only](LICENSE).
