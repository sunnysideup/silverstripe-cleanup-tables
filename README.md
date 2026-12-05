# Clean up tables

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-cleanup-tables.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-cleanup-tables)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cleanup-tables/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-cleanup-tables/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-cleanup-tables/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-cleanup-tables?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/cleanup-tables/version)](https://packagist.org/packages/sunnysideup/cleanup-tables)
[![License](https://poser.pugx.org/sunnysideup/cleanup-tables/license)](https://packagist.org/packages/sunnysideup/cleanup-tables)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/cleanup-tables/d/monthly)](https://packagist.org/packages/sunnysideup/cleanup-tables)

## TL;DR

Lets imagine you have 12 years worth of data and you want to archive part of this.

Here is the module for you.  It will create (if not exists) a table called:

`MyTable1_Archive` 

And move all the records from `MyTable1` into `MyTable1_Archive` where they are older than
a set number of days:

You can define it like this:

```yml
Sunnysideup\CleanupTables\CleanTable:
  tables:
    - MyTable1
    - MyTable2
  days_ago: 30
  post_fix: '_Archive'
```

Then run BuildTask.

`vendor/bin/sake dev/tasks/archive-old-records`

### IMPORTANT LIMITATION

This currently only works on simple tables, not on classes with several tables!

If you change the table you are archiving from, then you will need to manually update the archived table as well.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/cleanup-tables
```

### Configuration

In the `_config` folder you will find the `cleanup-tables.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `cleanup-tables.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).

