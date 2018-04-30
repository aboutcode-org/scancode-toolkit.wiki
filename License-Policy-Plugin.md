# License Policy Plugin
This plugin allows the user to apply policy details to a scancode scan, depending on 
which licenses are detected a particular file. If a license that has been specified in
the Policy file was detected by scancode, this plugin will apply that policy information
to the Resource as a new attribute: `license_policy`

## Policy File Specification
The Policy file is YAML (`.yml`) document with the following struture:
```
license_policies:
-   license_key: mit 
    label: Approved License
    color_code: '#00800'
    icon: icon-ok-circle
-   license_key: agpl-3.0 
    label: Approved License
    color_code: '#008000'
    icon: icon-ok-circle
-   license_key: broadcom-commercial
    label: Restricted License
    color_code: '#FFcc33'
    icon: icon-warning-sign
```

The only required key is `license_key`, which represents the scancode license key to 
match against the detected licenses in the scan results. 

In the above example, a 
discriptive label is added along with a color code and CSS `id` name for potential 
visual display.

## Using the Plugin
To apply License Policies during a ScanCode scan, the `--license-policy` option is 
needed. 

For example, the following command will run a File Info and License scan on 
`/path/to/codebase/`, using a License Policy file found at `~/path/to/policy-file.yml`:
```
$ scancode --info --license /path/to/codebase/ --license-policy ~/path/to/policy-file.yml --json-pp ~/path/to/scan-output.json 
```
