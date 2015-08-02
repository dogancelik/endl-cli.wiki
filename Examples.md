## Example #1 (JSON)

Create a file named `test.json`

```json
{
  "url": "http://www.mp3tag.de/en/download.html",
  "find": "div.download a",
  "filenameMode": ["urlBasename", "contentType"]
}
```

And run *endl-cli* with this command:

```sh
endl l test.json
```

**Tip: JSON and YAML both support arrays.**

## Example #2 (YAML)

Create a file named `test.yml`

```yaml
---
  - 
    url: "http://slimerjs.org/download.html"
    find: "a.btn"
    findIndex: 4
    filename: "slimerjs.zip"
    extract: 
      to: "C:/slimerjs"
      cdRegex: "^slimerjs"
      fileGlob: "*.png"
      maintainEntryPath: false
  - 
    download: "http://rammichael.com/downloads/7tt_setup.exe"
    execute: 
      - "/S"
```

Run *endl-cli* with this command:

```sh
endl l test.yml
```