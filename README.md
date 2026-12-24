# Laravel Logging (minvws/laravel-logging)

This package extends the [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) package and provides
a generic logging service for Laravel applications for the RDO platform. It allows to easily log events to the database,
syslog or other destinations.

## Installation

### Requirements

- PHP ^8.2
- Laravel 12 or 13 (`laravel/framework` ^12.0 | ^13.0)
- PHP extension `sodium`
- [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) ^0.4.0 (installed automatically)
- [rabbitevents/rabbitevents](https://github.com/rabbitevents/rabbitevents) ^9.1 | ^10.0 (installed automatically, used
  for writing log records to RabbitMQ)
- Composer

### Install

You can install the package via the composer package manager:

```bash
composer require minvws/laravel-logging
```

The `MinVWS\Logging\Laravel\LogServiceProvider` service provider is registered automatically through Laravel package
discovery.

### Setup

#### Database logging

To log to the database, there needs to be a (eloquent) model like the `AuditLog` model. The basic
`MinVWS\Logging\Laravel\Models\AuditLog` model is available and configured by default. Note that this model is just
an example, you can use your own model that might encrypt the actual data for instance.

To "connect" your model to the logging service, set the `auditlog_model` option (or the `AUDIT_MODEL` environment
variable) to the actual class to use. The class must extend the Eloquent `Model` class.

The default model can be created in pgsql with the following statement:

```sql
CREATE TABLE public.audit_logs
(
    email              character varying(320),
    request            json,
    pii_request        text,
    created_at         timestamp(0) without time zone,
    event_code         character varying(255),
    action_code        character varying(255),
    source             character varying(255),
    allowed_admin_view boolean,
    failed             boolean,
    failed_reason      text
);
```

Laravel migrations for this table are also available in the
[`database/migrations`](https://github.com/minvws/nl-rdo-laravel-logging/tree/main/database/migrations) directory of
this repository. They are not loaded automatically by the service provider.

## Configuration

The package merges its options into the `logging` configuration, so they can be configured in the `config/logging.php`
file of your application or through environment variables. The following options are available:

| Option                             | Environment variable                 | Default    | Description                                                                                      |
| ---------------------------------- | ------------------------------------ | ---------- | ------------------------------------------------------------------------------------------------ |
| dblog_enabled                      | `AUDIT_DBLOG_ENABLED`                | `false`    | Enable logging to the database                                                                   |
| dblog_encrypt                      | -                                    | (derived)  | Encrypt the data before writing to the database; enabled when `AUDIT_DBLOG_THEIR_PUB_KEY` is set |
| dblog_pubkey                       | `AUDIT_DBLOG_THEIR_PUB_KEY`          |            | The public key to use for database encryption (base64)                                           |
| dblog_secret                       | `AUDIT_DBLOG_OUR_PRIV_KEY`           |            | The private key to use for database encryption (base64)                                          |
| auditlog_model                     | `AUDIT_MODEL`                        | `AuditLog` | The model to use for logging to the database                                                     |
| log_full_request                   | `AUDIT_LOG_FULL_REQUEST`             | `false`    | Log the full HTTP request                                                                        |
| syslog_enabled                     | `AUDIT_SYSLOG_ENABLED`               | `false`    | Enable logging to syslog                                                                         |
| syslog_base64_encode_enabled       | `AUDIT_SYSLOG_BASE64_ENCODE_ENABLED` | `true`     | Enable base64 encoding for syslog, cannot be disabled when syslog encrypt is enabled             |
| syslog_encrypt                     | -                                    | (derived)  | Encrypt the data before sending to syslog; enabled when `AUDIT_SYSLOG_THEIR_PUB_KEY` is set      |
| syslog_pubkey                      | `AUDIT_SYSLOG_THEIR_PUB_KEY`         |            | The public key to use for encryption (base64)                                                    |
| syslog_secret                      | `AUDIT_SYSLOG_OUR_PRIV_KEY`          |            | The private key to use for encryption (base64)                                                   |
| syslog_channel                     | `AUDIT_SYSLOG_CHANNEL`               |            | The Laravel log channel to use for syslog logging; the default logger is used when empty         |
| rabbitmq_enabled                   | `AUDIT_RABBITMQ_ENABLED`             | `false`    | Enable logging to RabbitMQ                                                                       |
| rabbitmq_additional_allowed_events | -                                    | `[]`       | Additional events that can be logged to RabbitMQ                                                 |
| rabbitmq_log_pii                   | `AUDIT_RABBITMQ_LOG_PII`             | `false`    | Log PII data to RabbitMQ                                                                         |

There are currently three logging destinations available: the database, syslog and RabbitMQ.

See [minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger) for more information, for example on how
to generate an encryption keypair.

## Usage

To use the logger, inject or resolve the `LogService` class. This class has a single method, `log()`, which sends the
event to all enabled logging destinations:

```php
use MinVWS\Logging\Laravel\LogService;

$logger = app(LogService::class);
$logger->log((new UserLoginLogEvent())
    ->asExecute()
    ->withActor($user)
    ->withData(['foo' => 'bar'])
    ->withPiiData(['bar' => 'baz'])
    ->withFailed(true, 'invalid login')
);
```

The event classes and their fluent methods are provided by
[minvws/audit-logger](https://github.com/minvws/nl-rdo-php-audit-logger).

### Creating custom events

Creating a custom event is easy. You can create a new class that extends the
`MinVWS\AuditLogger\Events\Logging\GeneralLogEvent` class.

```php
use MinVWS\AuditLogger\Events\Logging\GeneralLogEvent;

class MyCustomEvent extends GeneralLogEvent
{
    public const EVENT_CODE = '991414';
    public const EVENT_KEY = 'my_custom_event';
}
```

## Development

Run the code style check, tests and static analysis (PHP_CodeSniffer, PHPUnit, PHPStan and Psalm):

```bash
composer test
```

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/nl-rdo-laravel-logging). For non-trivial changes, we recommend opening an issue first so
we can discuss your planned changes. This increases the chance that your pull request will be accepted.

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
