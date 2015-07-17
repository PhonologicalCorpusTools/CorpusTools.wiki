This page contains resources for developing with Phonological CorpusTools

## GUI

PCT uses PyQt5, which differs from PyQt4 primarily in the location of widgets in the API (QtWidgets rather than QtGui).  The `imports.py` file should take care of this, since all GUI imports should be done there.  GUI modules should then import via `from .imports import *`.

### Tutorials

* http://www.pythoncentral.io/series/python-pyside-pyqt-tutorial/ -This page has 8 tutorials for various aspects of PySide/PyQt (using Qt4 version, so ignore the importing, but the rest should be the same).  Also note that signals in `imports.py` are imported as `Signal` (similar to PySide) rather than `pyqtSignal`.
* http://zetcode.com/gui/pyqt5/ - Tutorial using PyQt5.

### API reference

* PySide (https://srinikom.github.io/pyside-docs/) Generally the same as PyQt4, more python oriented documentation
* PyQt4 (http://pyqt.sourceforge.net/Docs/PyQt4/classes.html) Same as PySide, copied from the Qt4 documentation (C++, not python, though it's pretty translatable)
* Qt5 (http://doc.qt.io/qt-5/) The actual version of Qt we're using. PyQt5's documentation just links to here.

## Testing

PCT uses `pytest` as its unit testing suite.  When creating new functions or when there are new bug reports, please create unit tests for them to prevent the issue from arising in the future (Relevant blog post: https://www.jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/)

Examples available here: http://pytest.org/latest/example/

## Code quality

A talk I highly recommend is by Raymond Hettinger at PyCon 2015 titled "Beyond PEP 8 -- Best practices for beautiful intelligible code" available at https://www.youtube.com/watch?v=wf-BqAjZb8M.

Good blogs:

* http://jeffknupp.com/
* https://www.reddit.com/r/Python

## Executable building

The current build process is unfortunately fairly fragmented.  

### Windows

For Windows, `esky` is used to make the executable (due to the possibility of self updating, not working yet).  To make an installer:

1. Run `python esk_setup.py bdist_esky` in the root directory, which will create a zip file in the `dist/` folder.
2. Unzip that in the same folder.
3. Run pct.iss using InnoSetup (http://www.jrsoftware.org/isinfo.php).  InnoSetup will create a Windows installer in the `Output/` folder.

### Mac

For Mac, `cx_freeze` is used to make the .dmg file.  To create the DMG, run `python cx_setup.py bdist_dmg`.  The resulting DMG will be in the `dist/` folder.