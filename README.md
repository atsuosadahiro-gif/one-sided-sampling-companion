# One-sided sampling of two spectral bands with a fixed phase and a nonnegative weight

Verification package v1.0.0 for [Atsuo Sadahiro, Hexagon 2612.05523v1](https://hexagonmath.org/2612.05523v1) · [ORCID](https://orcid.org/0009-0007-0245-0426)

The submitted main.tex is paired with the separate numerical checks from the F160 RC2 review. The submitted ZIP contained only main.tex. See the paper for proofs and the disclosure of AI assistance.

[Zenodo archive v1.0.0](https://doi.org/10.5281/zenodo.25506221)

## Reproduce

Extract QSPACE-Foundations-P2-v1.0.0.zip into a fresh directory. In that directory, use Python 3.12 (tested with 3.12.16) in a fresh virtual environment with assertions enabled.

```sh
sha256sum -c SHA256SUMS
python3 -m pip install -r requirements.txt
python3 -EB replay.py > replay.out
python3 -EB phase.py > phase.out
python3 -EB audit.py > audit.out
diff -u run.txt replay.out
diff -u phase.txt phase.out
diff -u audit.txt audit.out
```

- replay.py runs five checks in checks/ and compares their output with results.txt. Look for five matching logs and 26,970 flat-phase pairs. Inspect any log difference even if the script exits normally.
- phase.py checks 2,800 signs across 280 aligned offsets.
- audit.py checks 8,460 rational balances, tests an unpaired double zero and compares aligned, shifted and tilted numerical examples.

Floating-point values may differ across platforms. These finite tests do not prove the general sampling theorem or certify the integral estimates used from the first paper.

## License

© 2026 Atsuo Sadahiro. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the author, link the license and indicate changes.
