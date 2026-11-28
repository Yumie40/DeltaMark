# Multi-Scale Residual Generation for High-Fidelity Short-Text Invisible Image Watermarking

This repository provides public dataset manifests, source links and evaluation protocol documentation for the DeltaMark V1 PRL revision. It does not redistribute source images, model checkpoints or restricted source code.

## Scope

- CH15k: 12,000 training and 3,000 validation image manifests, including filenames and SHA-256 hashes.
- MIRFLICKR-25000: the 994-image cross-dataset subset manifest.
- Payload manifests for alphanumeric62, printable-ASCII95, uniform 56-bit and UTF-8 evaluations.
- Packet layout, evaluation scope, public dataset links and licensing boundaries.

The original images must be obtained from their upstream sources under the applicable licenses. The manifests are intended to make the exact splits and payload streams auditable and reproducible.

## Files

- `manifests/covers_ch15k_train_12000.jsonl`: ordered training-cover manifest.
- `manifests/covers_ch15k_val_3000.jsonl`: ordered validation-cover manifest.
- `manifests/covers_mirflickr_994.jsonl`: cross-dataset cover manifest.
- `manifests/payloads_*.jsonl`: frozen payload streams used in evaluation.
- [Dataset sources and citations](docs/DeltaMark_V1_datasets.md) provides dataset links, citation details and sharing terms.
- `protocols/PAYLOAD_AND_EVALUATION.md`: packet layout, payload alphabet, evaluation split and comparison rules.
- `SHA256SUMS.txt`: hashes of this package’s files.

## Dataset links

- CrowdHuman: https://www.crowdhuman.org/ and https://arxiv.org/abs/1805.00123
- MIRFLICKR-25000: https://press.liacs.nl/mirflickr/ and https://doi.org/10.1145/1460096.1460104

The press.liacs.nl site is a legacy site and may be unavailable. The ACM DOI page is the authoritative citation link.

## Payload and packet

The default training distribution is seven alphanumeric characters from a 62-symbol alphabet. The transmitted object is a 96-bit byte-packed packet: 7 data bytes and 5 stored ECC bytes, where 35 bits are effective ECC and 5 bits are alignment. This is not standard BCH(96,56).

Other payload distributions are evaluation-only and do not imply arbitrary-length or arbitrary-language support.

## Evaluation

The primary validation split contains 3,000 images. It uses ordered covers and fixed payload streams. Raw BER, raw exact match, bipolar NC and BCH-corrected exact recovery are distinct metrics. Native baselines use different payload sizes and/or no ECC, so raw native metrics are not directly ranked against DeltaMark BCH-exact recovery.

The private `water_test_4k` set is not used or shared.

## Rights and availability

No source-image archive, checkpoint, route-B candidate or restricted EMCAD-derived source is included. Third-party images remain subject to their upstream terms. Other checkpoints and evaluation scripts may be requested from the corresponding author, subject to those terms.

Once public access to the repository and manifests is verified, the PRL revision can use this statement:

> Public dataset manifests and source links are available at https://github.com/Yumie40/DeltaMark. Checkpoints and evaluation scripts are available from the corresponding author on reasonable request, subject to third-party licensing and dataset terms.
