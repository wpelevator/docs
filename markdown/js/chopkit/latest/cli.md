# Command line

```sh
chopkit render photo.jpg --width 800 --output photo.webp
```

| Command | Result |
|---|---|
| `chopkit render <input> --output <file>` | One image. The format follows the extension, or `--format` |
| `chopkit render <input> --job <file> --output-dir <dir>` | The `outputs` a [job](library.md#several-outputs) file lists, named `<input>-<number>-<width>w.<format>` |
| `chopkit inspect <input>` | The header, as JSON |
| `chopkit plan <input> [--job <file>]` | [What the job would do](library.md#plan-a-job), without rendering |

`-` reads stdin or writes stdout, and then messages go to stderr. `--timeout <seconds>` gives up after that long. A flag has the name of its [job key](library.md#job), so `maxPixels` is `--max-pixels`. `chopkit <command> --help` lists them.

| Exit code | Meaning |
|---|---|
| 0 | Done |
| 1 | The image can't be processed |
| 2 | Invalid options or job |
