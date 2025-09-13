You may wish to update FontForge's support for Unicode. This requires
building FontForge from source code.

Go to "Unicode" subdirectory of FontForge's sources.

    cd unicode/;

Run

    make makeutype;

Download these files:

    wget http://unicode.org/Public/UNIDATA/LineBreak.txt;
    wget http://unicode.org/Public/UNIDATA/NamesList.txt;
    wget http://unicode.org/Public/UNIDATA/PropList.txt;
    wget http://unicode.org/Public/UNIDATA/UnicodeData.txt;

Then run

    ./makeutype;

## Updating language and script lists (see [#5618](https://github.com/fontforge/fontforge/pull/5618))
* For each script in `scripts` in tottfgpos.c, copy its escaped, abbreviated code point set from [this UnicodeSet utility](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5Cp%7BU%CE%B2%3Asc%3DBali%7D&abb=on&esc=on&g=&i=)
* Apply regex regex substitutions to convert the abbreviated set to FontForge source code convention (e.g. `\u1B00-\u1B4C\u1B4E-\u1B7F` into `0x1b00, 0x1b4c, 0x1b4e, 0x1b7f`)
* For `localscripts`, copy the table from [OpenType’s script tag documentation](https://learn.microsoft.com/en-us/typography/opentype/spec/scripttags)
* Apply substitutions to convert entries (e.g. `Beria Erfe 	'berf'` into `{ N_("Beria Erfe"), CHR('b','e','r','f') },`.
* For `scripts` in lookupui.c, copy the same table and apply substitutions to get `{ (unichar_t *) N_("Beria Erfe"), NULL, 0, 0, (void *) CHR('b','e','r','f'), NULL, 0, 0, 0, 0, 0, 0, 1, 0, 0, '\0'},`.
* For `languages`, copy the table from [OpenType’s language system tag documentation](https://learn.microsoft.com/en-us/typography/opentype/spec/languagetags) and apply substitutions to get `Eastern Abenaki 	'AAQ ' 	aaq` into `{ (unichar_t *) N_("Eastern Abenaki"), NULL, 0, 0, (void *) CHR('A','A','Q',' '), NULL, 0, 0, 0, 0, 0, 0, 1, 0, 0, '\0'},`.
* **Note that these instructions are generic, and more manual edits might be necessary.** Some localizable language names might need `Script|` prefix.