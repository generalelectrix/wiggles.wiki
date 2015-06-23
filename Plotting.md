For simple plotting, we'll try out the pyqtgraph library, partially because that's what Chris is using at work :)

pyqtgraph runs on top of either PyQt or PySide; installation is easy with homebrew
```
brew install pyqt
```
To make this work with virtualenvs, you'll need to symlink the pyqt installation into your virtualenv (replace path components/version numbers where appropriate)
```bash
$ ln -s /usr/local/Cellar/sip/4.15.5/lib/python3.4/site-packages/*.* ~/{VIRTUALENVHOME}/{VIRTUALENVNAME}/lib/python3.4/site-packages/
$ ln -s /usr/local/Cellar/pyqt/4.10.4/lib/python3.4/site-packages/PyQt4/*.* ~/{VIRTUALENVHOME}/{VIRTUALENVNAME}/lib/python3.4/site-packages/PyQt4
```

