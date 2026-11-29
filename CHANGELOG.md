# Changelog

All notable changes to this project are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.1.0] - 2026-11-29

### Added

- **Graph Modeler support.** The toolkit now also runs in [Graph Modeler](https://graphmodeler.com), a desktop app for Windows, macOS and Linux that needs no Excel. Two project files, made by importing the Relationship Visualizer workbook into Graph Modeler, carry the same styles, SQL, views and settings:
  - `context-diagram-model-only.json`, to run against your own data;
  - `context-diagram-model-and-data.json`, which also holds the sample diagram.
- **Documentation for running the toolkit in Graph Modeler:** a tool comparison and quick start in the README, and in the user guide, step-by-step instructions, sharing with colleagues in Simple mode, the six views, and how to keep the project files in step with the workbook.

Relationship Visualizer remains fully supported, and free for any use. Graph Modeler is free for non-commercial use and needs a commercial license for work use.

## [1.0.0] - Initial Release

First release as a standalone repository. This toolkit grew out of the diagram-only context diagram example in the [Relationship Visualizer](https://github.com/jjlong150/ExcelToGraphviz) samples. It now adds:

- **RV-KGF knowledge graph export:** every style and every row carries structured properties.
- **An architecture design review prompt** that turns the knowledge graph into an AI-written assessment report.
- **Instance-level attributes** covering data classification, PII, authentication, failure handling, lifecycle and hosting.
- **A governance color scheme** tied to each connection pattern's approval status.
- **A user guide, a generated style catalogue, and text copies** of the styles and SQL for reviewable changes.
