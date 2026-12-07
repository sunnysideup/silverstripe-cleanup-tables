# Breaking changes: 5 -> main

Compared: `5` (262c8ff) -> `main` (3b88523), generated 2026-12-07.

## Summary

The `main` branch requires Silverstripe CMS 6 only, and the `ArchiveOldRecords` build task was rewritten to the new Silverstripe 6 `BuildTask` API.

## Breaking changes

### PHP

- `ArchiveOldRecords::run($request)` is removed and replaced by `protected execute(InputInterface $input, PolyOutput $output): int`. Code that calls `run()` directly will break. Run the task through the Silverstripe 6 CLI instead (`sake tasks:archive-old-records`).
- `ArchiveOldRecords::copyTable()` and `moveRecords()` (protected) now require a `PolyOutput $output` parameter. Subclasses that override or call them must be updated.
- The task now returns `Command::FAILURE` when not run on the CLI, and `Command::SUCCESS` otherwise. Output goes through `PolyOutput` instead of `echo` or `DB::alteration_message()`, so output format and wording differ. It also now prints "Created archive table: ...".
- `private static $segment = 'archive-old-records'` is replaced by `protected static string $commandName`. The task is no longer run through the old `dev/tasks/archive-old-records` URL. Update any scripts or cron jobs that use the old URL or command.
- `$title` is now typed `protected string`, and `$description` is now `protected static string`. Subclasses that redeclare them without these types or modifiers will break.

### Composer

- `silverstripe/cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to CMS 6 (and its PHP requirements), or stay on branch `5`.
