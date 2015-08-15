## Example #1

Downloads mp3tag.

```sh
endl d "http://www.mp3tag.de/en/download.html" "div.download a"
```

## Example #2 (JSON)

Create a file named `test.json`

```json
[
  {
    "url": "http://www.mp3tag.de/en/download.html",
    "find": "div.download a",
    "filenameMode": ["urlBasename", "contentType"]
  },
  {
    "url": "http://slimerjs.org/download.html",
    "find": "a.btn",
    "findIndex": 4,
    "filename": "slimerjs.zip",
    "extract":
      {
        "to": "C:/slimerjs",
        "cdRegex": "^slimerjs",
        "fileGlob": "*.png",
        "maintainEntryPath": false
      }
  }
]
```

:white_check_mark: **Tip: All options are explained [here](https://github.com/dogancelik/endl/wiki/Parser)**

And run *endl-cli* with this command:

```sh
endl l test.json
```

:white_check_mark: **Tip: Root object can be an array or an object.** (Same for YAML)

## Example #3 (YAML)

Create a file named `test.yml`

```yaml
---
  download: "http://rammichael.com/downloads/7tt_setup.exe"
  execute: 
    - "/S"
```

Run *endl-cli* with this command:

```sh
endl l test.yml
```

## Download #4
Download SlimerJS and extract all PNG files in `./slimerjs`
```sh
endl dx "http://slimerjs.org/download.html" "a.btn" -i 4 --mep --glob *.png --cdr ^slimerjs --to ./slimerjs
```

:white_check_mark: **Tip: Use [jsontoyaml.com](http://jsontoyaml.com/) to convert JSON to YAML.**