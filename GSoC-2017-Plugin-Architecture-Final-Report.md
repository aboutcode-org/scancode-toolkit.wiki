## Google Summer of Code 2017 - Final report

### Project: Plugin architecture for ScanCode

#### Goals:

##### Pre-scan plugins: [#719][719], [#528][528]
 - [x] Add hooks for pre-scan plugins
 - [ ] Add pre-scan plugins 
   - [ ] Add pre-scan plugin for archive extraction
   - [x] Add pre-scan plugin for ignoring files

##### Scan (proper) plugins:
 - [ ] Add hooks for scan (proper) plugins
 - [ ] Add scan proper plugins
   - [ ] Add plugins to add new scans
   - [ ] Add plugins to add dependency scan (those which can be used for further scanning)

##### Post-scan plugins: [#704][704]
 - [x] Add hooks for post-scan plugins
 - [ ] Add post-scan plugins
   - [x] Add post-scan plugin for marking `is_source` to true for directories with ~90% of source files

##### Format plugins: [#639][639]
 - [x] Add hooks for format plugins
 - [x] Add format plugins
   - [x] Add new format plugins as required (only csv for now)
   - [x] Port existing formats to plugins

- [x] Plugins should be able to add command line options
- [ ] Support plugins written in languages other than python

#### Pull requests:

[#528][528] **Add option to ignore files while scanning**
 - Add a command line option `--ignore` to ignore files or directories based on the supplied GLOB pattern.

[#639][639] **Basic plugin architecture and pluggable output formats**
 - Setup basic plugin architecture
 - Add hooks for format plugins
 - Port existing formats to plugins
 - Add CSV format as a plugin (port existing json2csv.py to a plugin)

[#704][704] **Post scan plugins**
 - Add hooks for post-scan plugins
 - Port `--only-findings` to a post-scan plugin
 - Add a sample post-scan plugin to mark `is_source` to true for all directories with ~90% of source files

[#709][709] **Group cli options in cli help**
 - Add cli options to pre-defined groups and display the options accordingly

[#719][719] **Pre scan plugins**
 - Add hooks for pre-scan plugins
 - Port `--ignore` option to a pre-scan plugin

[#738][738] **Add a `Resource` class to hold all scanned info for a resource (i.e a file or a directory)**
 - Ongoing

[528]: https://github.com/nexB/scancode-toolkit/issues/528
[639]: https://github.com/nexB/scancode-toolkit/issues/639
[704]: https://github.com/nexB/scancode-toolkit/issues/704
[709]: https://github.com/nexB/scancode-toolkit/issues/709
[719]: https://github.com/nexB/scancode-toolkit/issues/719
[738]: https://github.com/nexB/scancode-toolkit/issues/738