# waitfor-postgres

[![Build Status](https://github.com/go-waitfor/waitfor-postgres/actions/workflows/build.yml/badge.svg)](https://github.com/go-waitfor/waitfor-postgres/actions/workflows/build.yml)
[![Go Version](https://img.shields.io/github/go-mod/go-version/go-waitfor/waitfor-postgres)](https://golang.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

Wait for PostgreSQL to accept connections before starting an application or
running tests. This package registers both `postgres://` and `postgresql://` with
[waitfor v2](https://github.com/go-waitfor/waitfor). Each attempt uses
[lib/pq](https://github.com/lib/pq) to ping the database and closes the connection.

## Installation

Requires Go 1.26 or later.

```sh
go get github.com/go-waitfor/waitfor-postgres/v2
```

When upgrading from v1, add `/v2` to both module imports, handle the error from
`waitfor.New`, and use `time.Duration` values for retry intervals. Applications
using the original import paths can continue using the v1 releases.

## Quick start

```go
package main

import (
    "context"
    "log"
    "os"
    "time"

    "github.com/go-waitfor/waitfor-postgres/v2"
    "github.com/go-waitfor/waitfor/v2"
)

func main() {
    runner, err := waitfor.New(postgres.Use())
    if err != nil {
        log.Fatal(err)
    }

    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()

    err = runner.Test(ctx, []string{os.Getenv("DATABASE_URL")},
        waitfor.WithAttempts(10),
        waitfor.WithInterval(2*time.Second),
        waitfor.WithMaxInterval(5*time.Second),
    )
    if err != nil {
        log.Fatal(err)
    }

    log.Print("PostgreSQL is ready")
}
```

Set `DATABASE_URL` to a PostgreSQL connection URL. The probe passes the entire
URL to the driver, including the scheme, user information, database name and
query parameters. Percent-encode reserved characters in the username and
password.

```text
postgres://user:password@localhost:5432/app?sslmode=disable&connect_timeout=3
postgresql://user:password@db.example.com/app?sslmode=verify-full
```

Use `sslmode=disable` only for a local test server without TLS. The driver
defaults to port 5432. Set `connect_timeout` in seconds to bound connection
establishment. The context limits the overall wait, including retry delays.

## Waiting for multiple databases

Pass multiple URLs to `runner.Test` to check them concurrently. The wait
succeeds when every database has accepted a ping.

```go
databases := []string{
    "postgres://db1:5432/app_db",
    "postgresql://db2:5432/cache_db",
}
err = runner.Test(ctx, databases)
```

By default, waitfor makes up to five attempts per database, starting with a
five-second base interval and capping retry delays at one minute. Set
`waitfor.WithAttempts(0)` to retry until success or cancellation.

Use `errors.Is(err, context.DeadlineExceeded)` to detect a timeout. Formatted
wait errors omit credentials and query strings. Avoid logging the original
connection URLs.

## Tests

```sh
go test -race ./...
```

The PostgreSQL integration test runs in CI against a disposable database.
To run it locally, supply a URL for an existing test database on a server
without a database named `waitfor_missing_database`. The test pings both
schemes and verifies the error returned for a missing database.

```sh
WAITFOR_POSTGRES_TEST_URL='postgres://waitfor:waitfor@127.0.0.1:5432/testdb?sslmode=disable&connect_timeout=3' \
  go test -v -count=1 -run '^TestPostgresIntegration$' ./...
```

## License

[Apache License 2.0](LICENSE)
