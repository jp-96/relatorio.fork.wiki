Welcome to the relatorio.fork wiki!

# Installation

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

**relatorio**

* `pip3 install relatorio@git+https://github.com/jp-96/relatorio.fork.git#egg=relatorio[chart,fodt]`

https://github.com/jp-96/relatorio.fork.git

**context**

To execute `texexec` command, it is necessary to install `context`. The `texexec` command is used to render TeX files into PDFs.

* `sudo apt install context`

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

