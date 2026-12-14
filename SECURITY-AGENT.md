# Agent's HY Memory dependency patch

This branch retains HY Memory functionality and is based on the published
`hy-memory-v2.0.5` source. Its downstream version is `2.0.5+agent.3`.

Both the core and `all` extra require the exact reviewed ChromaDB security
commit `8f666e6778f8b44f4e8837df5328dc0718565ba3` from
`adybag14-cyber/chroma`. The ordinary PyPI `chromadb==1.5.9` package is not a
substitute: it is still affected by CVE-2026-45829, CVE-2026-45830,
CVE-2026-45831, and CVE-2026-45833. See that fork's `SECURITY-AGENT.md` and
collection-boundary regression suite for the source repair.

HY Memory supplies embeddings itself, so its primary and entity Chroma
collections explicitly disable Chroma's automatic embedding function. The
stored memory format and data directories are preserved.

The second patch requires Python 3.11, matching Agent's host baseline and the
patched Pillow/filelock releases. The SDK lock is regenerated across its
supported Python versions, including all extras. Reranking requires the
patched Transformers line; Qdrant's embedding extra requires Pillow 13.
The native Chroma closure is rebuilt from the pinned source, including its
PyO3, TLS, XML, YAML and ZIP dependency repairs. The October run of 19 focused HY Memory
store/SDK cases used the earlier +agent.2 Linux wheel.

MemHub's core also pins the patched SDK and Chroma by immutable Git commits,
and its own lockfile is regenerated. Its runtime version declaration and
lock-provenance regression agree with the source dependency. The October
offline SDK/network-policy/retrieval integration suite passed all 133 cases,
including real Chroma storage and locally hashed embedding assets.

The SDK and MemHub Python locks have zero high/critical OSV findings on
25 October 2026. Chroma's Cargo audit retains lower-severity and unscored
upstream reports; see its security note. These downstream package versions
are not upstream PyPI releases.


## December downstream lock refresh

The +agent.3 SDK consumes the merged storage fork above, with Arrow and
Parquet 59.3.3 and the updated locking, OAuth and telemetry dependencies.
Keep the SDK and MemHub pins immutable and scan their separate lockfiles
alongside the exact native Cargo.lock. Do not substitute the old published
wheel or infer that unscored advisories are fixed from a severity gate.
