# goey-gpu-model-weights

Public, commercial-clean ONNX weights baked into the Goey studio GPU worker image.

- clip.onnx / clip_text.onnx / clip_text_tokenizer.json — SigLIP2-base (Apache-2.0), 768-d, with a fused normalization adapter.
- scene.onnx / scene_labels.txt — Places365-ResNet50 (MIT), 365 scenes.

Produced by services/gpu-worker/scripts/export-onnx.py. Consumed via the CI build-args in .github/workflows/gpu-worker-image.yml.
