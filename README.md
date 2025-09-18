# StupidifyQuotes: turn “typographical quotes” into "typewriter quote"

The Unicode Consortium prefers "smart quotes" and musicbrainz and beets are
following this.
I Disagree
also endash(U+2013) to hyphen(U+2D)
also double prime to "

this will modify incoming metadata, and also provide a stupidify-quotes
command to edit existing items

https://www.unicode.org/charts/PDF/U0000.pdf
for double quote " U+0022, unicode 16.0 says
> preferred characters in English for paired quotation marks are
> 201C “ & 201D ”
for single quote ' U+0027, unicode 16.0  says
> 2019 ’ is preferred for apostrophe
> preferred characters in English for paired quotation marks are
> 2018 ‘ & 2019 ’

https://beets.readthedocs.io/en/stable/dev/plugins.html

## installation
```
pipx inject --force beets $PATH_TO_REPO
```
