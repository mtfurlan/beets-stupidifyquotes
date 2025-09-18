# StupidifyQuotes: turn “typographical quotes” into "typewriter quote"

The Unicode Consortium prefers "smart quotes" and musicbrainz and beets are
following this.

I Disagree

This plugin will modify incoming metadata, and also provide a stupidify-quotes
command to edit existing items

This also replaces a few other things like en dash and double prime

## installation
```
pipx inject --force beets $PATH_TO_REPO
```

## unicode
for double quote(`"`, U+0022)
[unicode 16.0](https://www.unicode.org/charts/PDF/U0000.pdf) says
> preferred characters in English for paired quotation marks are 201C “ & 201D ”

for single quote(`'`, U+0027) unicode 16.0  says
> 2019 ’ is preferred for apostrophe
>
> preferred characters in English for paired quotation marks are 2018 ‘ & 2019 ’
