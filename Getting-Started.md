## Compatibility
### Python Versions
WAFW00F is fully compatible with both versions of Python 2.x as well as 3.x. However the support for Python 2.x versions will shortly be dropped due to the [approaching end](http://pythonclock.org) of the version.

WAFW00F is now totally compatible/stable with __Python 3.x__ (preferably >= 3.4) versions at present.

### Operating Systems
WAFW00F has been tested on major Linux distributions (Arch, Debian, Ubuntu), Windows and Mac, and works as expected. Feel free to [report](https://github.com/enablesecurity/wafw00f/issues/) any bugs you might encounter.

### Colors
The new beautiful ASCII art is colored. On Linux based systems (and Linux Subsystems for Windows), you'll find colored outputs. However, Mac & Windows doesn't support ANSI escape sequences so the output won't be colored on Mac & Windows. However you can still flawlessly use WAFW00F on them.

### Dependencies
WAFW00F needs some libraries to run efficiently. Apart from in-built libraries, some require installation via `pip`.

Following are the dependencies that WAFW00F engine requires: 
- [requests](https://pypi.org/project/requests/) - For making HTTP queries.
- [pluginbase](https://pypi.org/project/pluginbase/) - A plugin parser for python based projects.

Rest of the Python libraries used by WAFW00F are standard libraries which come pre-installed with a Python 3.x interpreter.

## Installation
> If you're using some Debian based distros like Kali Linux, you will find pre-built packages. To install, just simply type in `apt-get install wafw00f`.
> Do note that we do not build these packages and therefore cannot provide support for this installation method.

For other distros:  

➲ Clone the repository locally and navigate to the directory.
```
git clone https://github.com/enablesecurity/wafw00f.git
cd wafw00f/
```
➲ Setup the tool.
```
python setup.py install
```
➲ Fire-up wafw00f.
```
wafw00f --help
```
You'll see the [list of arguments](https://github.com/enablesecurity/wafw00f/wiki/Usage#arguments-list) WAFW00F takes in. Once you supply the arguments properly, it confirms that the site is up and the fingerprinting process begins. For more info, head over to the [Usage](https://github.com/enablesecurity/wafw00f/wiki/Usage) section.