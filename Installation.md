# Installation

## Lara Inotify

To install the package, simply follow the steps below.

### Installation Via Composer

Install the package using Composer:

```
$ composer require octopyid/laravel-inotify

$ artisan vendor:publish --provider="Octopy\Inotify\InotifyServiceProvider"
```

### PCNTL

Process Control support in PHP is not enabled by default. You have to compile the CGI or CLI version of PHP with
--enable-pcntl configuration option when compiling PHP to enable Process Control support.

> Currently, this module will not function on non-Unix platforms (Windows).

---

## INOTIFY

This extension is not bundled with PHP.

### Installation On Debian / Ubuntu

```
$ apt install php8.0-inotify
```

### Installation Via PECL

Information for installing this PECL extension may be found in the manual chapter titled Installation of PECL
extensions. Additional information such as new releases, downloads, source files, maintainer information, and a
CHANGELOG, can be located here: » https://pecl.php.net/package/inotify.
