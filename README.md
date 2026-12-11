# gigaam-swift fixtures

Test data of [gigaam-swift](https://github.com/pantafive/gigaam-swift), kept out of the package repository so that
apps resolving the package do not download it. `scripts/fetch-fixtures.sh` there copies `GigaAMTests/` and
`GigaAMModelTests/` into the `Fixtures` directories of the test targets at the revision pinned in
`Tests/fixtures.revision`.

- `GigaAMTests/`: tier 1 fixtures written by `gigaam-fixtures tiny`: the tiny models with random weights, their
  reference outputs, features and segmentation cases, and the speech clips in `audio/` (sources in
  `audio/README.md`).
- `GigaAMModelTests/reference.json`: the reference transcripts of the real models, written by `gigaam-reference`.

The tiny models follow the GigaAM architectures under GigaAM's MIT license; the rest is under the MIT license in
`LICENSE`, except the audio clips, which are public domain recordings.
