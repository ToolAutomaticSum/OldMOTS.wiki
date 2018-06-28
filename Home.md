[![Build Status](https://travis-ci.org/ToolAutomaticSum/MOTS.svg?branch=master)](https://travis-ci.org/ToolAutomaticSum/MOTS)
[![Docs](https://img.shields.io/badge/java-docs-yellow.svg)](https://toolautomaticsum.github.io/MOTS/)
[![Wiki](https://img.shields.io/badge/MOTS-wiki-orange.svg)](https://github.com/ToolAutomaticSum/MOTS/wiki)
[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

# MOTS

MOTS (MOdular Tool for Summarization) is a summarization system, written in Java. It is as modular as possible, and is intended to provide an architecture to implement and test new summarization methods, as well as to ease comparison with already implemented methods, in an unified framework. This system is the first completely modular system for automatic summarization  and already allows to summarize using more than a hundred combinations of modules. The need for such a system is important. Indeed, several evaluation campaigns exist in AS field, but summarization algorithms are not easy to compare due to the large variety of pre and post-processings they use.

# Configuration

MOTS use two configuration files.

The first one is the method configuration file where you define which step you add to the [MOTS pipeline](https://github.com/ToolAutomaticSum/MOTS/wiki/MOTS-Architecture).

The second one is the [Multicorpus](https://github.com/ToolAutomaticSum/MOTS/wiki/) configuration file where you define the multicorpus you want to summarize. 


## Authors

* **Valentin Nyzam** - [ValNyz](https://github.com/ValNyz)

## License

This project is licensed under the GPL3 License - see the [LICENSE.md](LICENSE.md) file for details

## Acknowledgments

* Thanks to Aurélien Bossard, my PhD supervisor.
