<h1 align="center">MD Sabbir Hossain Rajib</h1>

<p align="center">
  <b>Senior Software Engineer &mdash; Backend &amp; DevOps</b><br/>
  Dhaka, Bangladesh
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/md-sabbir-hossain-rajib-78b735221/">LinkedIn</a> &middot;
  <a href="mailto:sabbir.hossain.rajib.official@gmail.com">Email</a> &middot;
  <a href="https://packagist.org/packages/sabbirhr/larashield">Packagist</a>
</p>

---

I build and operate backend services and the infrastructure behind them. My
work covers API design, database and cache performance, containerised delivery,
CI/CD, and the production troubleshooting that comes after release.

Where code is public I ship it with tests and a CI matrix, and I keep schema
changes additive, so installing a package never destroys data that is already
there.

### Focus

| Area | Scope |
| --- | --- |
| API engineering | REST API design, versioning and request validation in PHP 8 and Laravel; Express services in Node.js; PHPUnit coverage for critical paths |
| Data and performance | MySQL schema, index and query design; Redis caching; query profiling and slow-endpoint reduction |
| Delivery | Docker images and Compose environments; GitHub Actions pipelines; Nginx and Linux on AWS and DigitalOcean |
| Architecture | Composer packages and Laravel modules; policy and guard based access control; migration-safe schema changes |

### Selected work

**[larashield](https://github.com/SabbirHR/larashield)** &mdash; authentication and access control for Laravel

- **Problem:** every Laravel application rewrites the same register, login, role,
  policy and response-formatting code.
- **Approach:** one installable package &mdash; Sanctum tokens, spatie permissions
  with permission groups, auto-registered policies, audit logging, and an
  installer that adds its columns to an existing `users` table instead of
  replacing it.
- **Result:** published on Packagist, installs on Laravel 12 and 13, exposes 21
  API routes, six tagged releases from `v1.0.0` to `v1.4.0`, with a PHPUnit
  suite covering discovery, the guarded `users` migration and the auth flow.

**[response-builder](https://github.com/SabbirHR/response-builder)** &mdash; consistent API responses for Laravel

- **Problem:** every index endpoint repeats filtering, sorting, pagination and
  response envelope code.
- **Approach:** a single `ResourceService` with fluent setters, Spatie query
  filters, fuzzy search, date ranges and one JSON shape, backed by PHPUnit tests.
- **Result:** on Packagist as `v1.0.1`, with CI running five jobs across
  PHP 8.2&ndash;8.4 and Laravel 12 and 13.

### Public work

| Repository | Description | Stack |
| --- | --- | --- |
| [larashield](https://github.com/SabbirHR/larashield) | Authentication, roles and permissions for Laravel: Sanctum tokens, policies, audit log and a standard API response envelope. Published on Packagist. | PHP, Laravel |
| [response-builder](https://github.com/SabbirHR/response-builder) | Laravel API resource service: filtering, sorting, fuzzy search, date ranges and a consistent JSON response envelope. Published on Packagist. | PHP, Laravel |

```bash
composer require sabbirhr/larashield
composer require sabbirhr/response-builder
```

### Git activity

Contribution totals below include private work, not only this profile's public
history.

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=SabbirHR&theme=github" alt="Contribution summary: total contributions, public repos, years on GitHub" width="100%" />
</p>

<p align="center">
  <img src="https://ghchart.rshah.org/0e75b6/SabbirHR" alt="Contribution calendar for the last year" width="100%" />
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=SabbirHR&layout=compact&hide_border=true&count_private=true&langs_count=8" alt="Most used languages" height="170" />
</p>

### Contact

- **Email** &mdash; sabbir.hossain.rajib.official@gmail.com
- **LinkedIn** &mdash; [md-sabbir-hossain-rajib-78b735221](https://www.linkedin.com/in/md-sabbir-hossain-rajib-78b735221/)
- **Location** &mdash; Dhaka, Bangladesh
