The application is configurable through the `artushima.env` file located in the project directory. Each setting is described in the table below.

| **Setting**| **Description**| **Value**|
|-----------------------|--------------------------------------------------------------------------------------|-----------------------------------|
| FLASK_ENV             | Determines in what kind of environment the Flask application should run.             | - "development"<br>- "production" |
| APP_SECRET_KEY        | The secret key used for authentication.                                              | string                            |
| APP_HOST              | The name of the host for the Flask application.                                      | string                            |
| APP_PORT              | The port number for the Flask application.                                           | number                            |
| DB_URI                | The path to a file of the SQLite database.                                           | string                            |
| TOKEN_EXPIRATION_TIME | The amount of time after which authentication tokens should expire.                  | number                            |
| SUPERUSER_PASSWORD    | The password for the superuser, created when the application runs for the first time | string                            |
| TEST_BEARER_ENABLED   | Determines if it should be possible to authenticate with the test bearer token.      | boolean                           |