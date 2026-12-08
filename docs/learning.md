# Docs and tutorials

Last verified: 2026-12-08. The tutorials below were written for the [Phlex workshop at IISc Bengaluru](https://indico.cern.ch/event/1721472/) (October 2026) and may move to a permanent home. This page will be updated if they do.

## Phlex documentation

From the Phlex developers:

- [Phlex user guide and API reference](https://framework-r-d.github.io/phlex/): the first user-level documentation (November 2026). Covers stages, configuration, sources and providers, product selectors, unfolds and concurrency.
- [Phlex design](https://framework-r-d.github.io/phlex-design/): the framework design document. Read this for the concepts behind Phlex.
- [*Migrating to Phlex*](https://framework-r-d.github.io/phlex-examples/): how to move an `art` module to Phlex, with LArSoft's `GausHitFinder` as the worked example.
- [Installing Phlex](https://github.com/Framework-R-D/phlex/blob/main/INSTALLATION.md): build Phlex with Spack.

## Tutorials

| Tutorial | Level | What you do |
|---|---|---|
| [Phlex first steps](https://github.com/gavinsdavies/phlex-first-steps) (`phlex-first-steps.ipynb`) | Beginner | Build and run the Phlex examples, take a first look at FORM, and open a pull request. About 2 hours. |
| [Phlex deep dive](https://github.com/gavinsdavies/phlex-first-steps) (`phlex-examples-tutorial.ipynb`) | Intermediate | CMake targets and plugins, unfolds, a Python observer, and a mock neutrino analysis. |
| [FORM tutorial](https://github.com/aolivier23/form-tutorial-2026) | Intermediate | Write and read data products with FORM, Phlex's I/O system. |
| [Phlex examples](https://github.com/Framework-R-D/phlex-examples) | Intermediate | The developers' example applications and plugins. |

The notebooks expect the [DUNE Tech JupyterHub](https://dune-tech.rice.edu/jupyterhub/) and its `phaindia` kernel, which provides Phlex. Each repository's README has one-click launch buttons. The talks and slides are on the [workshop Indico page](https://indico.cern.ch/event/1721472/) (*PHLEX, a Next-Generation Framework for DUNE, and AI/ML Libraries in HEP*, IISc Bengaluru, 26–30 October 2026). The full workshop material is in [nuRiceLab/dune-tech_PHLEX_India](https://github.com/nuRiceLab/dune-tech_PHLEX_India).

For other DUNE tutorials, see the [DUNE training portal](https://dune.github.io/computing-training/).
