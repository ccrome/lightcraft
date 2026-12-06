# Experimental compressed Olympus ORF decoder (personal build)

This personal build restores the historical compressed ORF decoder from LightCraft commit `ba282d36` in a vendored copy of `craft-raw`. It is intended for local use and is not an upstream LightCraft support claim.

The decoder was previously removed because the project's provenance review was unresolved. The earlier clean-room and derivation claims were withdrawn. Restoring the historical code does not resolve that question or make a new provenance claim. Review that limitation before sharing binaries or presenting the decoder as independently derived.

Uncompressed ORF layouts remain handled by the regular decoder. Compressed ORF files use the restored sensor decoder when the maker-note parameters and stream header are recognized; otherwise decoding fails and LightCraft can use the embedded JPEG preview when present.

The library rechecks ORF records when it opens so records previously marked preview-only can be reconsidered by this build. Existing edits and histories are retained. A camera's compressed ORF variant may still be unsupported or may render differently from its embedded JPEG. Validate files from your own camera before relying on the results.
