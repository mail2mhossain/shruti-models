# Shruti models

Model files that [Shruti](https://www.korpustech.com) (শ্রুতি), KorpusTech's free
reading and dictation app for Windows, downloads when its user asks for them. They
are kept here so that Shruti's downloads keep working. The files are attached to
this repository's releases; nothing here is changed from the original.

## Bengali dictation: `ggml-bengali-medium-q4_0.bin`

Release [`bn-medium-v1`](../../releases/tag/bn-medium-v1)

| | |
|---|---|
| Size | 444,538,567 bytes |
| SHA-256 | `6ccc65d58a7915f8d9a6d3d45ec2d6d10c784bd2c7b40a5a6b053712040b51d1` |
| Format | whisper.cpp GGML, 4-bit (q4_0) |
| Licence | Apache License 2.0 (see [`LICENSE`](LICENSE)) |

An unchanged copy of `ggml-model-q4_0.bin` from
[SayedShaun/bengali-whisper-medium-ggml](https://huggingface.co/SayedShaun/bengali-whisper-medium-ggml)
on Hugging Face (commit `06e5be79bab49db9ebeff3ce8e8fb9d31fd9f800`), renamed. It is
SayedShaun's whisper.cpp conversion of
[SayedShaun/bengali-whisper-medium](https://huggingface.co/SayedShaun/bengali-whisper-medium),
which repackages a Whisper medium model retrained on Bengali speech by
**tugstugi (Erdene-Ochir Tuguldur), team Chimege**: the speech-recognition half of
the first-place solution in the
[Bengali.AI Speech Recognition](https://www.kaggle.com/competitions/bengaliai-speech)
competition on Kaggle. Whisper itself is by OpenAI (MIT).

All credit for the model belongs to its authors. Questions about the model itself
are best asked at its source.
