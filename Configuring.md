
## Config file
* The default location in which the series_reminder expects to find config file is `~/.config/series_reminder/config.yml`; use the `--config` option from the command line to change this location.

* The config file is created in the yaml format.

* **Note** that file is not created by default.

## Videoplayer execution command
* **Key:** `videoplayer_exec`

* **Default value:** `videoplayer_exec: "mpv"`

**Note** that execution command may uses arguments.

## Default regex for finding file with selected series
* **Key:** `default_regex`

* **Default value:** `default_regex: "[Ee]%%SERIES%%"`

For more information about creating regular expressions for series_reminder, visit the [wiki page](https://github.com/relmay/series_reminder/wiki/Creating-regular-expressions-for-series_reminder)

## Magic word
This is word that replace with number of series.

* **Key:** `magic_word`

* **Default value:** `magic_word: "%%SERIES%%"`

## Storage filename

This is file for store data that creates in the directories.

* **Key:** `series_filename`

* **Default value:** `series_filename: ".series"`