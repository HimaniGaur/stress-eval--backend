# Stress Evaluation — PHP Backend Prototype

A partial PHP/MySQL backend associated with the [Stress Evaluation Android app](https://github.com/HimaniGaur/stress-eval).

## Included code

| Location | Purpose |
| --- | --- |
| `index.php` | Dispatches registration or login based on submitted form fields. |
| `user.php` | User lookup, registration, and login database operations. |
| `getAllQuestions.php` | Reads questionnaire rows and returns a JSON response. |
| `db-connect.php`, `config.php` | Database connection and configuration. |
| `database/db1.sql` | Checked-in database export; inspect before importing. |
| `token/` | Notification-token registration and push-notification experiment. |

## Development requirements

The code expects PHP with `mysqli` and a MySQL database. Configure an isolated local database through `config.php` and review the schema and queries before importing any SQL. Use private development credentials and synthetic records. The historical token-table notes remain in [token/README.md](token/README.md).

A full deployment quickstart is intentionally unavailable: the public code does not provide the complete API expected by the Android client. In particular, the client references `storeUserResponses.php`, which is absent here.

## Known limitations

This is a legacy prototype, not a production authentication service. Registration/login uses MD5 password hashes and SQL constructed from input; these require implementation changes before deployment. Notification code depends on historical service configuration. No supported PHP/MySQL version matrix or automated test suite is supplied, and runtime behavior has not been verified in this documentation update.

## Contributing

Start with a minimal reproduction and the relevant endpoint. Good follow-up work includes documenting the complete API contract, replacing legacy authentication/database handling, and supplying reproducible development fixtures. Keep real user records and credentials out of issues and pull requests.
