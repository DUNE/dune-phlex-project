# Phlex releases

Phlex has made a prototype release every quarter since December 2025. All `0.x` releases are prototypes: some of the design is still missing, and the API can change between them.

<!-- --d is the number of days since 2025-12-01. The strip runs to 2027-05-25 (540 days). -->
<div class="release-strip" role="region" aria-label="Phlex release timeline, December 2025 to May 2027" tabindex="0">
<div class="release-strip__plot">
<div class="release-strip__quarter" style="--d: 31; --w: 90">Q1 2026</div>
<div class="release-strip__quarter" style="--d: 121; --w: 91">Q2 2026</div>
<div class="release-strip__quarter" style="--d: 212; --w: 92">Q3 2026</div>
<div class="release-strip__quarter" style="--d: 304; --w: 92">Q4 2026</div>
<div class="release-strip__quarter" style="--d: 396; --w: 90">Q1 2027</div>
<ol>
<li class="minor" style="--d: 21"><a href="#v01">v0.1</a><span>22 Dec</span></li>
<li class="minor" style="--d: 120"><a href="#v02">v0.2</a><span>31 Mar</span></li>
<li class="minor" style="--d: 211"><a href="#v03">v0.3</a><span>30 Jun</span></li>
<li class="patch" style="--d: 219"><span>.1, .2</span></li>
<li class="patch" style="--d: 227"></li>
<li class="minor" style="--d: 303"><a href="#v04">v0.4</a><span>30 Sep</span></li>
<li class="patch" style="--d: 311"><span>.1–.3</span></li>
<li class="minor latest" style="--d: 386"><a href="#v05">v0.5</a><span>22 Dec, latest</span></li>
<li class="minor planned" style="--d: 485"><a href="https://github.com/Framework-R-D/phlex/milestones">v0.6</a><span>due Mar</span></li>
</ol>
</div>
</div>

Large dots are feature releases and small dots are patches. The open dot is the due date of the developers' v0.6 milestone, 31 March 2027.

## What each release added

<div class="release-list" markdown>

<div class="release latest" markdown>

### v0.5: broader folds and unfolds { #v05 }

22 December 2026 · [v0.5.0 release notes](https://github.com/Framework-R-D/phlex/releases/tag/v0.5.0)

- Unfolds can take inputs from several data layers and produce several products. Folds can produce several products too.
- Pooled resources limit how many algorithms run at once, with the number of tokens set at run time.
- Explicit C++ providers can use resources.
- FORM files describe their own layout, so the reader no longer needs to be told the storage technology.
- The [user guide](https://framework-r-d.github.io/phlex/) now covers job configuration, plugins, resources, folds and unfolds.

**Before you upgrade:**

- A selector's `creator` must match the full name, for example `finder:find_seeds`.
- Explicit providers no longer take a name, and their layer moves to `index_set(...)`.
- Identifiers may contain only ASCII letters, digits and underscores, and must start with a letter.
- A fold must take at least one data product.
- Remove `technology` from `form_source` configurations. FORM files without a supported layout descriptor cannot be read.
- You need oneTBB 2023.2.0 or later. If you build with Spack, update your copy of the Phlex recipes.

</div>

<div class="release" markdown>

### v0.4: resources and stages { #v04 }

30 September 2026 · [v0.4.0 release notes](https://github.com/Framework-R-D/phlex/releases/tag/v0.4.0)

- Algorithms can share resources owned by the framework, including ones that only one algorithm may use at a time.
- Execution and product provenance keep track of the processing stage.
- A selector can leave out the data layer for eligible single-input algorithms.

**Before you upgrade:** every job needs a stage name, set by `stage` in the configuration or `--stage` on the command line.

**Patches**

- [v0.4.1](https://github.com/Framework-R-D/phlex/releases/tag/v0.4.1) (30 Sep): installation fixes.
- [v0.4.2](https://github.com/Framework-R-D/phlex/releases/tag/v0.4.2) (8 Oct): Python `concurrency` settings are applied correctly.
- [v0.4.3](https://github.com/Framework-R-D/phlex/releases/tag/v0.4.3) (8 Oct): unfolds with inputs from several layers stop with an error instead of giving wrong results. v0.5 supports them.

</div>

<div class="release" markdown>

### v0.3: reading files and input sources { #v03 }

30 June 2026 · [v0.3.0 release notes](https://github.com/Framework-R-D/phlex/releases/tag/v0.3.0)

- Phlex can read data products from FORM files.
- You can write your own input source, and Phlex registers its providers for you.
- Algorithms downstream of an unfold can use the products it makes.
- Numba-compiled transforms run without the Python interpreter lock.

**Before you upgrade:** `product_query` is now `product_selector`.

**Patches**

- [v0.3.1](https://github.com/Framework-R-D/phlex/releases/tag/v0.3.1) (8 Jul): installs the missing `driver.hpp` header.
- [v0.3.2](https://github.com/Framework-R-D/phlex/releases/tag/v0.3.2) (16 Jul): products from user-defined sources reach output modules, and two memory and selector bugs are fixed.

</div>

<div class="release" markdown>

### v0.2: drivers and richer selection { #v02 }

31 March 2026 · [v0.2.0 release notes](https://github.com/Framework-R-D/phlex/releases/tag/v0.2.0)

- You can write C++ drivers for fixed data hierarchies.
- Algorithms can combine products from different layers of the same hierarchy path.
- Python providers can emit Python data products.
- User-defined C++ products can be written to file.

**Before you upgrade:** Phlex needs C++23. Products are selected by creator, layer and suffix instead of `"name"_in("layer")`.

</div>

<div class="release" markdown>

### v0.1: first prototype { #v01 }

22 December 2025 · [v0.1.0 release notes](https://github.com/Framework-R-D/phlex/releases/tag/v0.1.0)

- C++ algorithms run as transforms, observers, folds and unfolds. Python algorithms run as transforms and observers.
- Jobs are configured in Jsonnet or JSON.
- FORM writes products of basic types.

</div>

</div>

## See also

- [All Phlex releases on GitHub](https://github.com/Framework-R-D/phlex/releases)
- [Milestones and scope](migration-status.md): the DUNE program milestones, F1 to F7
- [Docs and tutorials](learning.md)

Last verified: 2026-12-23, against the GitHub release notes.
