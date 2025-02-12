Welcome to the relatorio.fork wiki!

# Installation

**pycairo**

* `pip3 install pycairo`

Installing Pycairo requires `pkg-config`` and `cairo`` including its headers. Here are some examples on how to install those for some platforms:

* Ubuntu/Debian: `sudo apt install libcairo2-dev pkg-config python3-dev`
* macOS/Homebrew: `brew install cairo pkg-config`
* Arch Linux: `sudo pacman -S cairo pkgconf`
* Fedora: `sudo dnf install cairo-devel pkg-config python3-devel`
* openSUSE: `sudo zypper install cairo-devel pkg-config python3-devel`

https://pycairo.readthedocs.io/en/latest/getting_started.html

**pyyaml**

* `pip3 install pyyaml==5.3.1`

**pycha**

* `pip3 install pycha@git+https://github.com/BonaFideIT/pycha3.git`

https://github.com/BonaFideIT/pycha3.git

**relatorio**

* `pip3 install relatorio@https://github.com/jp-96/relatorio.fork.git#egg=relatorio[chart,fodt]`

https://github.com/jp-96/relatorio.fork.git
