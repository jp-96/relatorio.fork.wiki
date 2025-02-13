Welcome to the relatorio.fork wiki!


# Installation

**preparation**

* `sudo apt update`
* `sudo apt install libcairo2-dev pkg-config python3-dev`
* `sudo apt install context`

**relatorio**

* `pip3 install relatorio@git+https://github.com/jp-96/relatorio.fork.git#egg=relatorio[chart,fodt]`

https://github.com/jp-96/relatorio.fork.git

**installed**

```bash
$ python -V
Python 3.11.4
$ texexec
TeXExec | version 6.2.1 - 1997-2009 - PRAGMA ADE/POD
:

```

```bash
$ pip list
Package      Version
------------ -----------
Genshi       0.7.9
lxml         5.3.1
pip          25.0.1
pycairo      1.27.0
pycha        0.7.1.dev0
python-magic 0.4.27
PyYAML       5.3.1
relatorio    0.11.2+jp96
setuptools   67.8.0
six          1.17.0
wheel        0.40.0
```


# Example

```bash

cd examples

python -m demo_chart
python -m demo_context
python -m demo_odf
python -m demo_repository

```

**rendered**

* output_basic.odt
* output_big.odt
* output_complicated.odt
* output_presentation.odp
* output_template_basic.odt
* output_basic.pdf
* output_columns.odt
* output_pivot.ods
* output_sheets.ods
* hbar.svg
* line.png
* pie.png
* vbar.svg


# Developer

**preparation**

* `sudo apt update`
* `pip3 install --upgrade pip`

**pycairo**

* `pip3 install pycairo`

Installing Pycairo requires `pkg-config`` and `cairo`` including its headers.

* `sudo apt install libcairo2-dev pkg-config python3-dev`

https://pycairo.readthedocs.io/en/latest/getting_started.html

**pyyaml**

* `pip3 install pyyaml==5.3.1`

**pycha**

* `pip3 install pycha@git+https://github.com/BonaFideIT/pycha3.git`

https://github.com/BonaFideIT/pycha3.git

**context**

To execute `texexec` command, it is necessary to install `context`. The `texexec` command is used to render TeX files into PDFs.

* `sudo apt install context`
