PHPDoc types sniff
==================

This is a basic PHPDoc types checker, that checks types are well formed and conform to native types (if any), and optionally that they conform to PSR-5.  It may be useful if you have a PHP project with a lot of the old-style `include` or `require` constructs, rather than `use`, that would make configuring a proper static checker (like PHPStan or Psalm) difficult.  It's a plugin for PHP CodeSniffer (PHPCS).

It doesn't support global constants or PHP 8.4 getters and setters.

Use
---

**Local install via Composer**

`composer require jamescnz/phpdoctypessniff`

Then check your project with:

`./vendor/bin/phpcs --standard=JamesCNZGeneric --ignore=vendor/,node_modules/ .`

Replace the standard JamesCNZGeneric with JamesCNZPSR5 or JamesCNZMoodle if appropriate.

**Global install via Composer**

`composer global require jamescnz/phpdoctypessniff`

Then check your project with something like:

`~/.config/composer/vendor/bin/phpcs --standard=JamesCNZGeneric --ignore=vendor/,node_modules/ <path to project>`

The binary path may vary, and replace the standard JamesCNZGeneric if appropriate.

**GitHub Actions**

An example of a GitHub Actions workflow can be found here:

https://github.com/james-cnz/moodle-format_multitopic/blob/master/.github/workflows/phpdoctypessniff.yml

Again, replace the standard if appropriate.