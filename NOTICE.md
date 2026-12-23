# Dreamtold voice pack v1

What is in it, and where it comes from:

- `model.int8.onnx`, `voices.bin`, `tokens.txt`: Kokoro-82M v1.0 (hexgrad), as
  converted to int8 ONNX by the sherpa-onnx project (k2-fsa). Apache License 2.0;
  see `LICENSE-kokoro.txt`.
- `dict.txt`: the CMU Pronouncing Dictionary (Carnegie Mellon University), one
  pronunciation per word, plus a few hand-written fixes. BSD-style licence; see
  `LICENSE-cmudict.txt`.
- `lts.bin`: a letter-to-sound model trained by Dreamtold on CMUdict alone.

No espeak-ng data or code and no misaki data are included.
