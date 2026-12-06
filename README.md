# ACE Music for LlamaIndex

Install the package with Python 3.10 or later.

```sh
python -m pip install llama-index-tools-acemusic-acedatacloud
```

Copy your [application key](https://platform.acedata.cloud/console/applications) and set it in the environment that runs LlamaIndex.

```sh
export ACEDATACLOUD_API_TOKEN="YOUR_APPLICATION_API_KEY"
```

```python
from llama_index.tools.acemusic_acedatacloud import AceMusicToolSpec

spec = AceMusicToolSpec()
tools = spec.to_tool_list()
```

The package exposes native tools for ideas, custom lyrics and titles, reference MP3 import, cover, two-reference mashup, lyrics, and task retrieval. Each paid operation is attempted once. Save the task ID and call `acemusic_get_task` with that ID until the group reaches a terminal state. Use completed tracks from the returned task. [API contract](https://github.com/AceDataCloud/ACEMusicAPI) · [中文](readme/README_zh_Hans.md)

## Distribution

Publishing a reviewed GitHub release with a matching `vX.Y.Z` tag builds and attaches the wheel and source archive after the offline tests pass. The separate PyPI workflow checks the published SHA-256 digests before uploading those same files. The package can also be built from the checkout.

Reference asset tools require `acedatacloud>=2026.11.29.0`, which this package installs. Import a MIDI file or video, save the original task ID, and pass the delivered asset ID and type to v1.1 idea generation. Existing image assets can be retrieved or listed for free. Image imports and new image-based song requests temporarily return HTTP 503.
