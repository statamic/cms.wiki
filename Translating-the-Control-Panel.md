Translations are kept in the [Statamic core](https://github.com/statamic/three-cms) inside `resources/lang`. Pull Requests with changes to these files will be reviewed and merged swiftly.

## Generating Translation Files

```
php translator generate
```

By default, only existing languages will be generated. If you would like to contribute a new language, specify it as an argument:

```
php translator generate fr
```

Generating a translation file will populate it with empty strings. If you don't want to manually enter all the strings, you can have Google Translate do it. You need an API key.

```
php translator translate fr --key=123
```

You may review and update existing translation files. This provides a nice way to correct any mistakes. It will loop over each line in the requested file, show you the key, the English phrase, and the current translated phrase. You can enter a new translation if you like.

```
php translator review fr messages
```