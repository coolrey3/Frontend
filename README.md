# Frontend

PHP footer components for the **Mobile Repair Techs** internal portal.

## Files

| File | Purpose |
|------|---------|
| `footer.php` | Primary footer — renders a styled navigation bar with links to internal tools |
| `footerrestore.php` | Backup/restore version of the footer with alternative link set |

## Local Development

Requires PHP 7.4+.

```bash
# Start a local dev server
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## Code Quality

```bash
# Install dev dependencies (PHP_CodeSniffer)
composer install

# Check code style (PSR-12)
composer lint

# Auto-fix style issues
composer lint-fix
```

## CI

GitHub Actions runs a PHP syntax check and PSR-12 style check on every push and pull request (see `.github/workflows/ci.yml`).
