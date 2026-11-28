# Payload and evaluation protocol

Companion materials for *Multi-Scale Residual Generation for High-Fidelity Short-Text Invisible Image Watermarking*.

## Training payload

- Default alphabet: 62 symbols (`A–Z`, `a–z`, `0–9`).
- Default payload: seven characters.
- Default transmitted packet: 96 bits, byte-packed.
- Stored layout: 7 data bytes + 5 ECC bytes.
- ECC storage contains 35 effective ECC bits and 5 alignment bits.
- Do not describe this as standard BCH(96,56).

## Evaluation payloads

- `payloads_alnum62_3000.jsonl`: default alphanumeric evaluation stream.
- `payloads_ascii95_3000.jsonl`: printable ASCII evaluation stream.
- `payloads_uniform56_3000.jsonl`: uniform 56-bit binary stream.
- `payloads_utf8_3000.jsonl`: UTF-8 text within the same seven-data-byte budget, with padding.

The distributions are separate protocols. Results must not be interpreted as arbitrary-length, arbitrary-language or physical-channel robustness.

## Images

- CH15k train: 12,000 ordered cover images.
- CH15k validation: 3,000 ordered cover images.
- MIRFLICKR: 994 images used only for cross-dataset evaluation.
- The private `water_test_4k` 19-image set is excluded.

## Metrics

Report these separately:

- raw bit error rate (BER);
- raw exact-payload recovery;
- bipolar normalized correlation (NC);
- BCH-corrected exact recovery;
- clean encoded-image fidelity;
- distortion relative to the cover.

Do not directly rank native uncorrected metrics against BCH-corrected exact recovery. RoSteALS and MBRS are native-protocol references, not controlled same-packet baselines.

## Partial training result

The p=0.10 evaluation uses checkpoint step 127,504 as a partial-training reference because of the submission deadline. It is not a completed 200k-step experiment and must be labeled accordingly. Training was not stopped.

## Omitted configurations

The minimum revision scope has nine active configurations: four architecture comparisons and five JPEG quality/probability comparisons. JPEG center seed654, independent 400k budget and identity-STE are not claimed in this revision.

## Data availability

The dataset manifests and source links are included in this package. Other checkpoints and evaluation scripts are available from the corresponding author on reasonable request, subject to third-party licensing and dataset terms.
