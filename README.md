# SuperCapture speakers add-on

Releases of the speakers add-on for [SuperCapture](https://supercapture.io): the models that tell who speaks when in a recording, so the audio editor's transcripts are labelled by speaker, on your own computer.

SuperCapture installs it from Settings › Library › Transcripts and reads the newest release's `manifest.json`, which lists each file with its size and SHA-256. There's no code here, only release files.

## What's in a release

- `pyannote-segmentation-3.0.onnx`: [pyannote segmentation 3.0](https://huggingface.co/pyannote/segmentation-3.0), as exported to ONNX by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) (`sherpa-onnx-pyannote-segmentation-3-0`), unchanged. MIT License.
- `3dspeaker-campplus-en-16k.onnx`: [3D-Speaker](https://github.com/modelscope/3D-Speaker) CAM++ (English, 16 kHz), as exported to ONNX by sherpa-onnx, unchanged. Apache License 2.0.
- `LICENSES.txt`: both licenses in full.
- `manifest.json`: the files, for the installer.

Releases are first published as pre-releases for testing; SuperCapture only takes the latest full release.
