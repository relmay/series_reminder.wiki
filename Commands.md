# Summary
    -o, --open-series [SERIES]       Open the specified series.
    -c, --config [FILE]              Read config from file.
    -s, --set-series [SERIES]        Set last series.
    -r, --set-regex [REGEX]          Set custom regex.
    -n, --next-series                Open next series.
    -p, --show-previously            Open previously series.
    -l, --show-last                  Show number of last viewed series.
    -i, --init                       Init program here.
    -v, --version                    Show version of program.

## init
* This command forces the creation of a file for storing data about the series and the local regular expression.

* In most cases, this is a **useless** command, because Series Reminder does this automatically.

## set-regex
* This command sets up a local regular expression.

* Example:

  `$ series -r "[eE]%SERIES%"`

More information about regular expressions in Series Reminder can be found [here](https://github.com/relmay/series_reminder/wiki/Creating-regular-expressions-for-series_reminder).