Setup multiple versions of the [HashLink VM](https://hashlink.haxe.org) on multiple operating systems:

```yaml
jobs:
  test:
    name: HashLink VM ${{matrix.version}} on ${{matrix.platform}}
    runs-on: ${{matrix.platform}}
    strategy:
      matrix:
        platform: [macos-latest, ubuntu-latest, windows-latest]
        version: [<=1.10, latest, nightly]
    steps:
      - uses: actions/checkout@v5
      - uses: krdlab/setup-haxe@v2
      - uses: haxefoundation/setup-hashlink@v1
        with:
          version: ${{matrix.version}}
      - run: hl --version
      - run: haxe test.hxml
```
