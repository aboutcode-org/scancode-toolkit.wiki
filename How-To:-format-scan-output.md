# How to specify `scancode` output format
Currently, `scancode`'s default behavior is output scan results in `.json` format. For example, running the command `scancode /path/to/target/dir` will output scan results in json format to `stdout`. A command in this format: `scancode /path/to/target/dir /path/to/output.json` will save the scancode results to the specified `json` file. 

If you wish to have a more human-oriented visual display of scancode results, you can pass a `--format` argument to scancode. The following commands: 
- `scancode --format html /path/to/target/dir /path/to/output.html`