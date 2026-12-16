# Research priorities and production-cost drivers in cultivated meat

[**Download the eight data and code files together (16.2 MB)**](https://github.com/SolarAscent/cultivated-meat-cost-alignment/releases/download/v1/Research_data.zip) · [Zenodo record](https://zenodo.org/records/23636735)

This repository provides an alternative download for the data and reproducibility code published by Tianyang Song, Haotian Zhou and Xinwei Jiang on 25 October 2026. The eight files match the MD5 checksums of Zenodo version 1. The release bundles those files in a single ZIP for convenience.

## Using the files

1. Extract `Research_data.zip` into an empty folder, or download the eight files individually from this repository.
2. Extract `analysis.zip`, `data.zip`, `external.zip`, `scripts.zip` and `source_data.zip` into that same folder, keeping the directory structure. Each archive already contains its own top-level folder.
3. Follow [README.txt](README.txt) for dependencies and reproduction commands. Start with `python scripts/verify_data.py`. The full upstream cost model requires external resources listed in `external/`.

## Verification

[ZENODO-MD5.txt](ZENODO-MD5.txt) lists the eight original checksums. [SHA256SUMS.txt](SHA256SUMS.txt) also includes the checksum of the combined archive. To verify all nine files on macOS, place the combined archive, the eight extracted files and the checksum list in one directory and run `shasum -a 256 -c SHA256SUMS.txt`.

## Citation and licence

Song, T., Zhou, H., & Jiang, X. (2026). *Research priorities and production-cost drivers in cultivated meat: data and code for a quantitative alignment analysis* (v1) [Dataset]. Zenodo. [10.5281/zenodo.23636735](https://zenodo.org/records/23636735).

The original deposit is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). The deposited files are unchanged. Third-party dependencies retain their own terms.
