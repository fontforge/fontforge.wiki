# Names

Generally speaking function names have camel case and variable names have snake case or are just all lower case without underscores. Function names sometimes start with an underscore, often as an indication that it has restricted use or is fragile but cannot be static.

Function variants with added arguments (e.g. copying a function to add a flag parameter and having the original function signature call the new one with that parameter set to 0) also tend to start with one or more underscores.

# Indentation

Older files (the vast majority of the repository) are indented with a combination of spaces and
tabs on a tab==8 spaces basis. The first indentation level is four spaces, the next is a tab, the next is a tab and four spaces, the next is two tabs, and so forth. Contributors modifying these files are asked to use this style for consistency.

Newer files substitute 8 spaces for the tabs, and are consistent with these astyle flags:

```
astyle --style=java --pad-oper --unpad-paren --pad-header --indent=spaces --add-brackets --align-pointer=name
```

Older code tends to put `return`, `break`, and `continue` statements at shallower indentation levels. This is now discouraged (or at least optional). However, contributors are discouraged from changing the indentation of existing lines unless they are modifying those lines or directly adjacent lines. 

# Braces

Start braces are typically on the same line as the function definition, conditional, or loop statement while the end brace is on its own line, as in:

```
CharViewTab* CVGetActiveTab(CharView *cv) {
    if (cv->tabs == NULL) {
        // This happens when used by the bitmap view, which doesn't support tabs
        return &cv->cvtabs[0];
    }
    int tab = GTabSetGetSel(cv->tabs);
    return &cv->cvtabs[tab];
}
```

# Other spacing

`if` guards often have spaces separating the content from the parentheses. They tend to *not* have spaces separating operands from comparison operators but this is not mandatory.

# Other

In loops `++i` is typically used instead of `i++` but this is also not mandatory. 