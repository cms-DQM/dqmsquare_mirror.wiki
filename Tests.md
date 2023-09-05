# Tests

Automated tests can be found in the `/tests` directory.

By default, they will try to load configuration values from the local environment or `.env` file. This means that they will try to connect the Postgres server configured in your configuration. 

Tests also run (by GitHub actions) by default, every time commits are pushed to GitHub. Test configuation can be found in the [`tests.yaml`](../blob/master/.github/workflows/tests.yaml) file.