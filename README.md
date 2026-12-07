# Quality Control of WGS

Welcome to the repository for the GA4GH WGS Quality Control (QC) Standards. The standards define a set of QC metrics for whole genome sequencing data, along with usage guidelines, reference implementations and benchmarking resources. The work is developed by the QC of WGS workgroup in the GA4GH Genomic Knowledge Standards (GKS) Work Stream.

- **Rendered documentation:** https://ga4gh.github.io/quality-control-wgs/
- **GA4GH product page:** https://www.ga4gh.org/product/whole-genome-sequencing-wgs-quality-control-qc-standards

The documentation is written in Markdown, built with [MkDocs](https://www.mkdocs.org/) using the Read the Docs theme, and hosted on GitHub Pages.

## Navigating this repository

The documentation is stored in the `/docs` folder, with a subfolder corresponding to standards definition, implementations and benchmarking. The main text content for each specifation can be found in these files:

 - Metric definitions: [/docs/metrics_definitions/README.md](/docs/metrics_definitions/README.md)
 - Reference Implementions: [/docs/implementations/README.md](/docs/implementations/README.md)
 - Implementions Benchmarking: [/docs/benchmark_resources/README.md](/docs/benchmark_resources/README.md)


## Status

**Current release: [v1.0.0](https://github.com/ga4gh/quality-control-wgs/releases/tag/v1.0.0)**, approved by GA4GH as a standard.

v1.0 covers **short-read germline WGS** data. It defines post-alignment metrics, such as coverage, mapping, insert size and contamination, and post-variant-calling metrics, such as SNV and indel counts and ratios.

Work on **version 2** is under way. 

## Contributing

We welcome contributions and feedback. To propose a change:

1. Open an [issue](https://github.com/ga4gh/quality-control-wgs/issues), or start a conversation in [Discussions](https://github.com/ga4gh/quality-control-wgs/discussions).
2. Edit the relevant files in the `docs` folder and submit a pull request against `main`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for our conventions on issues, branches and pull requests. Open issues and pull requests are reviewed in workgroup calls.


## Mailing list and meetings

The workgroup has a Google Group (mailing list) for anyone who wants to contribute to the standard or follow its progress. To join, contact Beatrice Amos at [beatrice.amos@ga4gh.org].

Workgroup meetings are open to all. By taking part, attendees agree to follow the GA4GH [Standards for Professional Conduct](https://www.ga4gh.org/document/code-of-ethics-and-community-conduct-cecc/).


## License

See [LICENSE](LICENSE).
