![](https://github.com/FPGAwars/apio-ide/raw/master/doc/apio-ide-logo.png)

Experimental open FPGA IDE

## Installation

1. [Install apio](http://apiodoc.readthedocs.io/en/stable/source/installation.html)
2. Install all tools: `apio install --all`
3. [Install Atom](https://atom.io/)
4. Install Apio-ide package: Edit > Preferences. + Install: search and install _apio-ide_
5. Add your `echo $PATH` in Settings:
 ![](https://github.com/FPGAwars/apio-ide/raw/master/doc/apio-ide-setting.png)
6. Restart Atom

NOTE: debian users can also install the application and its packages by executing:

```bash
$ curl -sSL http://fpgalibre.sf.net/debian/go | sudo sh
$ sudo apt-get install apio
```

## Quick start

1. Open an empty folder. E.g. leds
2. Create an example: Apio > Examples and select the example.

 ![](https://github.com/FPGAwars/apio-ide/raw/master/doc/apio-ide-examples.png)
3. Verify, Build, Upload, Clean, Simulate and launch the Time analysis using the toolbar or the menu

 ![](https://github.com/FPGAwars/apio-ide/raw/master/doc/apio-ide-toolbar-menu.png)
4. Also you can check the pinouts in Apio > Boards Pinouts.

> Note: use only one project folder in the top level tree to avoid this Atom Core issue: https://github.com/noseglid/atom-build/issues/419.

 ![](https://github.com/FPGAwars/apio-ide/raw/master/doc/apio-ide-screenshot-1.png)
