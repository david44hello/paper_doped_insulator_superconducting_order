# Removing a Few Electrons Provably Creates Superconducting Order in a 3D Model Insulator with Tightly Bound Electron Pairs

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-26)  
**Permanent record:** https://mathpreprints.org/RKNBT.DBSJV  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25659029  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25659028

## Abstract

We prove for a model in three dimensions that an insulator of strongly interacting electrons develops superconducting order when it is doped with a small density of holes. The model is a simple form of the two-orbital (bilayer) t-J model that is discussed for the nickelate superconductors, here on the cubic lattice: two orbitals on each site, at most one electron in each orbital, hopping t between neighboring sites within each orbital, and the usual antiferromagnetic exchange J between the two orbitals of a site, which is an attraction in the singlet state. With one electron in each orbital nothing can move, and the system is an insulator with a gap. We prove: if the chemical potential of the pairs of holes is larger, by about ρ·2t²/J with a small number ρ, than the value at which they enter, so that the density of the holes is between two constants times ρ, and if t/J is small enough, depending on ρ, then the singlet pairs of electrons have off-diagonal long-range order, uniformly in the volume, in the ground state and at low positive temperature. At each low positive temperature, fixed in units of 2t²/J, and for t/J small enough, now depending on this temperature, too, the doped system on a torus also has a positive superfluid stiffness, and as a function of an external magnetic flux through the torus its free energy has the period hc/2e, up to exponentially small errors, with barriers between the multiples of hc/2e that grow at least like the logarithm of the size. We do not prove the Meissner effect. The hopping t is much smaller than J here (in the nickelates it is larger), so that the exchange binds the two electrons of a site into a singlet pair, and these pairs condense. For weakly coupled Hubbard cells, with an on-site repulsion and no exchange term, superconducting order was proved by Cao in December 2026 at a mean density of one electron per site, where reflection positivity can be used. That method needs reflections that exchange electrons and holes, and doping breaks them. We use instead that the exchange term can be expanded as if it measured the content of every site at random times: the partition function is a sum over the results of these measurements with weights that are exactly nonnegative, at every chemical potential. The results draw the paths of the pairs of holes, and these paths can be exchanged over long distances, as in the recent proof for the dilute Bose gas.

## Contents

- `paper/doped_insulator_superconducting_order_v1.pdf`: the paper (v1, 86 pages).
- `paper/doped_insulator_superconducting_order_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-26 14:40:27 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981698** (`2026-12-26 15:32:26 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
