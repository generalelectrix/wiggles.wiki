For simple plotting, we'll try out the pyqtgraph library, partially because that's what Chris is using at work :)

pyqtgraph runs on top of either PyQt or PySide; installation of the latter is easy with homebrew
```
brew install pyqt
```
You can test the installation by running
```
brew test pyqt
```
To make this work with virtualenvs, you'll need to symlink the pyqt installation into your virtualenv (replace path components/version numbers where appropriate)
```bash
$ ln -s /usr/local/Cellar/sip/4.15.5/lib/python3.4/site-packages/*.* ~/{VIRTUALENVHOME}/{VIRTUALENVNAME}/lib/python3.4/site-packages/
$ ln -s /usr/local/Cellar/pyqt/4.10.4/lib/python3.4/site-packages/PyQt4/*.* ~/{VIRTUALENVHOME}/{VIRTUALENVNAME}/lib/python3.4/site-packages/PyQt4
```
Pyqtgraph installs normally from pip.  Check out the pyqtgraph examples by running
```python
import pyqtgraph.examples as pge
pge.run()
```

