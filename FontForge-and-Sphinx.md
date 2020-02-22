This page describes how Sphinx is used in the context of FontForge.

See also: [the rST primer](https://www.sphinx-doc.org/en/master/usage/restructuredtext/basics.html), [docutils documentation](https://docutils.sourceforge.io/docs/ref/rst/restructuredtext.html), and Sphinx's documentation on [Roles](https://www.sphinx-doc.org/en/master/usage/restructuredtext/roles.html), [Domains](https://www.sphinx-doc.org/en/master/usage/restructuredtext/domains.html) and [Directives](https://www.sphinx-doc.org/en/master/usage/restructuredtext/directives.html).

## Documents and headings

All documents should start with a title:

```rst
My document
===========
```

The length of the underline must match the length of the title. Subsequent headings may be made by using a different character for the underline. In reStructuredText, what character you use for the underline generally doesn't matter, but try to follow the [Python](https://devguide.python.org/documenting/#sections) guidelines on this.

Make sure your document is somehow included in a `toctree`, otherwise your document won't be linked into the TOC and Sphinx will complain.

## General rST syntax

reStructuredText is sensitive to indentation, moreso that (Github-flavored) markdown in particular:

```rst
This is one paragraph. You may break it across multiple lines for readability.
Aim for each line being 80 characters or less.

This is the second paragraph.
```

### Inline markup

```rst
Links to external sites are specified like `so <https://fontforge.org>`__

.. _mylabel:

How you link internal references depends - you may create explicit
:ref:`references <mylabel>`, you may refer to specific :doc:`documents <mydocname>`,
:envvar:`ENVIRONMENT_VARIABLES`, :ff:func:`functions <Open()>`,
and :py:meth:`methods <fontforge.font()>` - plus many more.

Inline math is written like this :math:`x^2`. It is rendered by mathjax,

Inline images are defined like so |my-image| - they are done through
substitutions. Define your substitutions close to where it's used. [#f1]_

.. |my-image| image:: /images/my-image.png

.. [f1] This is a footnote.# 
```

### Directives and layout elements

Directives are similar to commands issued that describe something more
substantial than just a block of text. They begin with two dots:

```rst
.. image:: /images/myimage.png
   :align: left

.. figure:: /images/myfig.png

   A figure with a caption

.. list-table::
   :caption: A table

   * - row 1, col 1
     - row 1, col 2
   * - row 2, col 1
     - row 2, col 2

::
   
   This is a code block

If you have a paragraph of text, you may shorthand it, like so: ::

   This is also another code block

.. code-block::
   :highlight: py

   You may also explicitly declare a code block and the highlighting used

.. math::

   x = a + b \frac{t - t_1}{t_2 - t_1}

```

Note the spacing - content is indented by 3 spaces from the start of the directive. You generally require an empty line between the start of the directive and any content within it. Options are listed immediately afterwards as field lists (the lines where you go e.g. `:caption: A table`).

### How directives are used in FontForge

Use of tables is generally discouraged, as it is difficult to make tables display nicely across a wide range of devices. However, they are sometimes necessary, especially for tabular data. Wherever possible, use the `list-table` syntax described above to write tables, as it is easier to write and change in the future. The only case where you might need to use a 'drawn' rST table is if you require colspans or rowspans. Do not use tables for layout (consider using `flex-grid`s instead).

Use the `note` and `warning` directives to highlight certain points of interest.

There is also a custom `flex-grid` directive, which lays out content in a flexbox-based grid. There is a 600px breakpoint, which collapses the grid at resolutions smaller than that. Syntax is similar to the `list-table` directive, but it allows an unequal number of columns per row.

```rst
.. flex-grid::
   :class: flex-center

   * 1 2 5
   
     - Row 1, col 1: flex: 1
     - Row 1, col 2: flex: 2
     - Row 1, col 3: flex: 5
   * - Row 2, col 1: flex: 1 (default)
     - Row 2, col 2: flex: 1 (default)
   * 0 5

     - Row 3, col 1: flex: none
     - Row 3, col 2: flex: 5
```

By default, all columns have equal widths, and will try to expand to fit the container. You may override this behaviour by specifying a list of integers at the start of each row, which specifies the flex value for that column. Valid values are in the range of 0-5 inclusive.

There are also a bunch of classes that help modify the layout of the grid (such as `flex-center`, to center the grid). These are defined in custom.css.

