# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Upcoming

### Changed

- port to omnibenchmark api 0.8: named entrypoints (one module per dataset and per pipeline), underscore ids, `--output id=PATH` outputs
- modules own their environments (pixi/rv lock projects built into GHCR images); the plan's apptainer definitions are gone
- `metrics` is a gather per dataset (tidy `metrics.tsv`, one row per run and clustering algorithm); the report is a global gather instead of a metric collector
- phase timings are obkit 0.2.0 events (`obkit-events.jsonl`, timing only) instead of `timings.json`; resolutions and clustering runs stay in `clustering_info.json`
- modules parse their arguments with obkit's cli and declare no param defaults: the plan sets every param explicitly
- omnibenchmark is pinned in `pixi.toml` (0.8.2); CI validates with it
- every pipeline builds its neighbour graph once, timed as its own `neighbors` phase: clustering times no longer include it (OSCA rebuilt the graph for every clustering run, scrapper and bixverse once per algorithm, and scanpy/rapids timed it with UMAP)
- each clustering call of the resolution search is its own phase (`louvain_run`, `leiden_run`); `num_runs` and `per_run_seconds` in the timings come from them

### Added

- conda route: every environment also has a pinned conda file synced from its module (`pixi run sync-envs`, `pixi run run-conda`)
- brisc and bixverse pipelines (ported by Mark Robinson in omni-training)

## [v1.1](https://github.com/scrna-bench/pipelines-plan/releases/tag/v1.1)

### Added

- reparameterize `n_cluster` (number of clusters) with `d_cluster` (delta number of clusters with respect to true number of clusters for a dataset)
- average leiden and louvain times across multiple function calls
- add GPU load times for the `rapids` pipeline

## [v1.0](https://github.com/scrna-bench/pipelines-plan/releases/tag/v1.0)

A benchmark of single-cell RNAseq analysis pipelines focused on preprocessing.

The repo includes a benchmark plan that can be used in isolation to run the benchmark in its entirety.
The `envs` folder includes `apptainer` definitions that are used to build the images used by the benchmark.
