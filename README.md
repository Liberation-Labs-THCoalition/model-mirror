# model-mirror

Exact copies of small open models that Liberation Labs uses, published as **release files**
(the models are too big for normal commits). For containers that can't reach Hugging Face.

Nothing here is modified. Check every file against the sha256 in its release notes before use.

## Releases

- **bge-small-en-v1.5-5c38ec7**: BAAI/bge-small-en-v1.5 (MIT license), downloaded from the
  official Hugging Face repo at commit `5c38ec7c405ec4b44b94cc5a9bb96e735b38267a`.
  `pooling_config.json` is the repo's `1_Pooling/config.json`, renamed because release
  files can't have folders.
