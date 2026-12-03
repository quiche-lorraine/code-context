# Contributing

Thanks for your interest in `code-context`! Bug reports, feature ideas and pull
requests are welcome.

## Setup

Requirements: PHP 8.2 or later and Composer.

```bash
git clone https://github.com/quiche-lorraine/code-context
cd code-context
composer install
```

Try the CLI against the bundled fixture project:

```bash
cp -r tests/Fixtures/symfony-mini /tmp/cc-demo
php bin/code-context generate --cwd=/tmp/cc-demo
ls /tmp/cc-demo/.code-context
```

## Before opening a pull request

All three must pass:

```bash
composer test   # PHPUnit
composer lint   # PHPStan, level 6
composer cs     # PHP-CS-Fixer, dry-run (use `composer fix` to apply)
```

CI runs the suite on PHP 8.2, 8.3 and 8.4, with both the lowest and the highest
supported dependency versions (Symfony 6.4 to 8). If you touch code that depends
on a Symfony component, you can reproduce the lowest-deps job locally with:

```bash
composer config --unset platform.php
composer update --prefer-lowest --prefer-stable && composer test
git checkout composer.json composer.lock
```

The committed `composer.lock` is resolved for PHP 8.2 (`config.platform.php`
in `composer.json`), so `composer install` works on every supported version.

## Conventions

- Every PHP file declares `strict_types=1`; coding standard is `@PSR12`.
- Add or update tests for any behaviour change. Analyser and extractor changes
  are best covered with a small fixture under `tests/Fixtures/`.
- Changes to the shape of `context.json` or to MCP tool outputs affect existing
  users: mention them explicitly in the pull request.
- One topic per pull request.

## Language

Code, comments, commit messages, issues and pull requests are in English.

## Reporting bugs and security issues

Open an issue using the bug report template. For anything security-related,
follow [SECURITY.md](SECURITY.md) instead of opening a public issue.

## License

By contributing, you agree that your contributions are licensed under the
[MIT License](LICENSE).
