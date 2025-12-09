Set up a specific version of the [HashLink VM](https://hashlink.haxe.org):

```yaml
jobs:
  test:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v5
      - uses: krdlab/setup-haxe@v2
      - uses: HaxeFoundation/setup-hashlink@v1
        with:
          version: =1.15.0
      - run: hl --version
      - run: haxe test.hxml
```
