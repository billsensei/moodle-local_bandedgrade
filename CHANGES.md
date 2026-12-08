# Changes in the latest version

What changed or was added since the previous version of `local_bandedgrade`. The full history is in [changelog.md](changelog.md).

## Unreleased

Marketplace summary: Tests now also cover PHP 8.4 and the oldest supported databases. No change to the plugin itself.

- CI. The test matrix is now 8 jobs: each Moodle branch (5.0 to 5.3) on its lowest PHP with MariaDB and on PHP 8.4 with PostgreSQL, using the lowest database version the branch supports. PHP 8.4 was not tested before. No change to the plugin itself.
- Tests. The tests no longer call two functions that Moodle 5.2 deprecated (`duplicate_module`, `course_delete_module`).
