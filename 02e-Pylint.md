# Pylint

[pylint documentation](https://pylint.pycqa.org/en/latest/index.html)

PyLint is a commonly used tool that checks Python code for errors and supports good Python code patterns. Pylint supports the PEP8 (Style Guide for Python).

Pylint should use the config file "pylintrc".


## Installation:

> `pip install pylint` <br>

or <br>
> PyCharm > Preferences > Project: webscraper > Python interpreter > click "+" > search "pylint" > Install Package
Running pylint: <br>
e.g. To run pylint on the module "item_factory.py", you have to open the Terminal in PyCharm and type in the following expression: <br>
`pylint item_factory.py` <br>

If you get an error "No module named item_factory.py (fatal)", you have to type in the whole path of the file; <br>
e.g. in my case:
`pylint /Users/andreaheigl/git/webscraper/crawler/item_factory/item_factory.py`

## How to use Pylint Plugin:

Download Pylint from Pycharm Marketplace 

(MacOS: Preferences -> Plugin -> Search for Pylint in Marketplace)

(Windows: File -> settings -> Plugin -> Search for Pylint in Marketplace)

Look up Path of Pylint installation: `which pylint` or `where pylint`

Copy Path

Open Preferences -> Pylint, then add Path to "Path to Pylint executable", then add pylintrc path to "Path to pylintrc"

You are now able to find Pylint in your views at the bottom.

<img width="1254" alt="grafik" src="https://user-images.githubusercontent.com/81689945/169856653-9772760d-ccfb-4bd9-816b-63c6941ab1c2.png">




## Pylint output:

> {path}:{line}:{column}: {msg_id}: {msg} ({symbol})

e.g.
> (file:////Users/andreaheigl/git/webscraper/crawler/item_factory/item_factory.py:3) :0: C0411: standard import "import logging" should be placed before "from lxml import etree" (wrong-import-order)

To understand the messages (e.g. C0411 or wrong-import-order) search the {msg_id} or {symbol} in the documentation: [Pylint Messages](https://pylint.pycqa.org/en/latest/user_guide/messages/messages_overview.html)