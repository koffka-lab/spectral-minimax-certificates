# Sharp compression and complexity of spectral minimax certificates

Reproducibility materials for the manuscript prepared for **Numerical Algorithms**.

**Authors:** Koffka Khan; Winston Elibox; Shanta Ramnath.  
**Correspondence:** Koffka.Khan@uwi.edu.

## Download the complete supplement

Use the attached **[ESM_1.zip](https://github.com/koffka-lab/spectral-minimax-certificates/releases/download/v1.0.0-numerical-algorithms/ESM_1.zip)** in [release v1.0.0-numerical-algorithms](https://github.com/koffka-lab/spectral-minimax-certificates/releases/tag/v1.0.0-numerical-algorithms). It contains the computational code, inputs, numerical records, exact certificates, checks and editable manuscript sources for the current paper. The release also supplies an external SHA-256 checksum; the archive contains a per-file SHA-256 manifest.

**A checkout or GitHub's automatic Source code ZIP contains repository documentation, not the complete supplement. Download the ESM_1.zip release asset.** A release does not imply journal acceptance or publication.

## Contents and reproduction

- `expanded_computational/`: UCI HAR, ISOLET, Covertype and Sensorless Drive Diagnosis; five seeds and eight methods; all 140 planned settings, including 100 admitted models and 40 assumption failures. Full standalone timings, exact certificates and Pareto/runtime analysis are retained.
- `pipeline_computational/`: standalone SLSQP and conic pipelines on 55 admitted image-derived models, with the pruning-only comparison.
- `benchmark_computational/`: CIFAR-10, EMNIST Balanced and Fashion-MNIST; five seeds, eight methods and retained model-assumption failures.
- `theory_computational/`: deterministic generators, 89 finite-family certificates, 78 compression certificates and structural checks.
- `source/`: the current LaTeX manuscript, bibliography, class/style dependencies and six vector figures.

Extract the archive and follow each directory's README. Dataset source URLs, hashes, transformations and applicable notices are supplied. The four-domain raw source archives are obtained with the included download script; derived sufficient statistics, rational models and recorded outputs are bundled. The studies have different designs and must not be pooled as independent replications. No GPU is required.

For an exact replay of the additional four-domain results, from `expanded_computational/` run:

```sh
python3 -B -S validate_expanded.py
python3 -B -O -S validate_expanded.py
python3 -B -S test_boundary.py
python3 -B -O -S test_boundary.py
python3 -B -S test_output_boundary.py
python3 -B -O -S test_output_boundary.py
```

These exact checks use the Python standard library. Full numerical reproduction uses the dependencies and commands in the study READMEs. Preserve an archive copy: some reproduction programs write results into their study directories.

## EMA data: private, access only upon request

The EMA water-quality data associated with earlier work, controlled analysis extracts, derived water-quality inputs and associated provenance remain private. **Access is available only upon request to Koffka Khan at Koffka.Khan@uwi.edu.** They are not included in this public repository or its release assets. The historical archive is excluded in full to avoid redistributing embedded controlled data. These materials are not inputs to the seven-dataset experiments reported in the current paper.

## Interpretation and reuse

The compression theorem and the measured advantages of SLSQP with exact certification are distinct: SLSQP retains its original certificate in all 100 admitted additional cases. The certified upper-lower gap is not measured actual regret. Five timing ranges overlap against unchanged SOCP despite all SLSQP three-run medians being lower. No universal speed advantage, statistical heavy-tail law, classification superiority or guaranteed theoretical breakthrough is claimed.

Certificates concern the supplied projected rational models. The checker does not rely on solver acceptance but shares rational arithmetic helpers with the producer; it is not formally verified. Third-party dataset and LaTeX licence notices are retained. No blanket licence overriding those notices or granting access to EMA data is created. AI assistance is disclosed in the manuscript.

## Citation

Khan, K., Elibox, W., and Ramnath, S. (2026). *Sharp compression and complexity of spectral minimax certificates: reproducibility materials*. GitHub release v1.0.0-numerical-algorithms. https://github.com/koffka-lab/spectral-minimax-certificates/releases/tag/v1.0.0-numerical-algorithms
