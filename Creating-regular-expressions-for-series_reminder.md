## Description
* Series Reminder uses Ruby Regex format. 
* The most important thing you need to know is that the magic word `%%SERIES%%` is replaced with the number of series.
* The magic word can be changed in the [configuration file](https://github.com/relmay/series_reminder/wiki/Configuring#magic-word)
* Default regular expression may changes in the [config file](https://github.com/relmay/series_reminder/wiki/Configuring#default-regex-for-finding-file-with-selected-series)

## The easiest way to write a regular expression.
We have directory with the following files:

```
Shameless.US.S-08.E-01.WEB-DLRip.Rus.Eng.AlexFilm.avi
Shameless.US.S-08.E-02.WEB-DLRip.Rus.Eng.AlexFilm.avi
Shameless.US.S-08.E-03.WEB-DLRip.Rus.Eng.AlexFilm.avi
```

To write a regular expression for this directory, we need to take a part of the filename before the series and replace it with `%%SERIES%%` magic word.

```
$ series -r "Shameless.US.S-08.E-%%SERIES%%"
$ series -n
```

It is enough to specify only part of the filename.

## A more complex way of writing regular expressions

You can try to write a more universal regular expression than the standard one.

For example, you can try to consider several variants of the prefix number of the series:
```
$ series -r ".*[eE][-_\.]%%SERIES%%"
```
_You can experiment on the site like [this](http://www.rubular.com/)._