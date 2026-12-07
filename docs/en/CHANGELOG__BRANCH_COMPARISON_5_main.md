# Breaking changes: 5 -> main

Compared: `5` (262c8ff) -> `main` (2be9fcc), generated 2026-12-07.

## Summary

`main` requires Silverstripe CMS 6 only, and the `ArchiveOldRecords` build task was rewritten to the Silverstripe 6 BuildTask API (new command name, `execute()` method, output through `PolyOutput`).

## Breaking changes

### PHP

- `ArchiveOldRecords::run($request)` is removed and replaced by `protected function execute(InputInterface $input, PolyOutput $output): int`. Code or subclasses that override or call `run()` will break. Move the logic into `execute()` and return `Command::SUCCESS` or `Command::FAILURE`.
- `ArchiveOldRecords::copyTable()` and `moveRecords()` (both protected) now require a `PolyOutput $output` parameter. Subclasses that override or call them must update their signatures and calls.
- The task prints through `PolyOutput::writeln()` instead of `echo` and `DB::alteration_message()`. The output format differs. Anything that parses the output may break. A new "Created archive table: ..." message is also printed.
- The `private static $segment = 'archive-old-records'` config static is replaced by `protected static string $commandName = 'archive-old-records'`. The name is the same, but code that reads or overrides `segment` (for example in YAML) no longer has an effect. Use `commandName`.
- Property types changed: `$title` is now `protected string`, and `$description` is now `protected static string`. Subclasses that override them with other declarations will cause fatal errors. Match the new declarations.
- Running the task from a browser or by URL (`dev/tasks/archive-old-records`) is not supported the same way. Run it through the CLI, as in `sake tasks:archive-old-records` (unconfirmed exact command syntax).

### Composer

- `silverstripe/cms` constraint changed from `^4.0 || ^5.0` to `^6.0`. Sites on CMS 4 or 5 can no longer install this branch. Upgrade the site to Silverstripe CMS 6 first.
