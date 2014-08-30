## Python API considerations

### Arguments: type checking, type handling

#### Sequences

In many places within the `python.c` code the `PySequence_*` APIs have been used.  This is likely because this allows users to flexibly use either `list` or `tuple` arguments.  `(("Abc", 123),("Name", 99))` and `[["Abc", 123],["Name", 99]]` can both be accessed using the `PySequence_*` APIs - the code need not care how the user generated the input arguments.

However, text `string`, `range`, and binary `bytes` data strings are also sequences.  Using only the `PySequence_*` checking is not enough to prevent accidental unintended data input.

When you really want only `list` or `tuple` arguments you need to check specifically for those:
```
    if ( !PyTuple_Check(value) && !PyList_Check(value)) {
            PyErr_Format(PyExc_TypeError, "Value must be a tuple or a list" );
            return( -1 );
    }
```
After a check like this it is perfectly valid to use APIs such as PySequence_Size() or PySequence_GetItem().

#### Strings

One large and painful change between Python version 2 and version 3 was the use of Unicode strings in the newer version.  Even years later people are having trouble with this essential difference between versions.  That this difference is also seen as requiring use of different Python APIs causes problems for us and everybody else.

PyBytes_* ...

### Generalized argument parsing

PyArg_ParseTuple() ...

Gotcha about mixed memory alloc/free'ing when using PyArg_ParseTuple() ...

## Gotchas

Some of the Python APIs are not quite the same as similarly-named APIs.  The Python developers have looked at the desired patterns of use and made the APIs more *convenient* for those uses.  Unfortunately that means API 'FooBar' may not act similarly to API 'OpenBar'.  

### PySequence_GetItem()

PySequence_GetItem() allows flexible access to any kind of sequence, such as `tuple`s or `list`s.  This is convenient as we don't have to care exactly how users generated data arguments.  But the PythonDevs added a catch.  See this comparison of similarly-named APIs:
```
 PyObject* PyList_GetItem(PyObject *list, Py_ssize_t index)
    Return value: Borrowed reference.

 PyObject* PyTuple_GetItem(PyObject *p, Py_ssize_t pos)
    Return value: Borrowed reference.

 PyObject* PySequence_GetItem(PyObject *o, Py_ssize_t i)
    Return value: New reference.
                  ^^^
```
The first two APIs give you access to a value so you can look at it.  The last API gives you a *new reference* to a value.  This means that with `PySequence_GetItem()` you need to begin worrying about Python's reference counting mechanisms.

Every time you use that API you'll need to plan when/where you will release the new reference:
```
        PyObject *aglyph = PySequence_GetItem(glyphs,i);
            .  .  .  .  .  .  .  .  .  .  .  .  .
        Py_DECREF(aglyph);
```
Where is this a problem in existing `python.c` code?  There are many examples where code did not know about this gotcha, e.g.
```
        smpl.err = PyFloat_AsDouble(PySequence_GetItem(args,0));
```
We got a value and converted it to a double and saved that value into our data structure.  Wonderful.  But we had
incremented the reference counter on the original argument value, and promptly lost the new reference.  That input argument will never be garbage-collected by Python and so this is a memory leak.