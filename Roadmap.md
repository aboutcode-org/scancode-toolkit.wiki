
# Legend

:white_check_mark: | completed | :clock1030: | In progress | :white_large_square: | Planned, not started
-------------------|-----------|-------------|-------------|----------------------|----------------------

# Next release


### license detection
- :white_check_mark: approximate license detection
- :white_check_mark: unknown license detection

### additional clue detection
- :white_check_mark: URLs, emails, authors 

### UI
- :white_check_mark: improved scans GUI now its own project: https://github.com/nexB/aboutcode-manager 
 -  :white_check_mark: License summary
 -  :white_check_mark: Copyright summary
-  :white_large_square: built-in help

### Other
- Data exchange :white_check_mark: conversion of scan results to CSV: https://github.com/nexB/scancode-toolkit/blob/bfb8e0037ffa983913f0739cc8fcdb2521e58077/etc/scripts/json2csv.py
- :white_check_mark: improved error handling, verbose and diagnostic output


### speed! and controlled resources usage
- :white_check_mark:  accelerate license detection indexing and scanning; include caching
- :white_check_mark: scan using multiple processes to speed up overall scan
- :white_check_mark: cache per-file scan to disk and stream final results


***

# Other work in progress

### UI
- :white_check_mark: Enhanced scan results navigation: Spawned as its own project: https://github.com/nexB/aboutcode-manager 
- :clock1030: ScanCode server

### packaged code metadata details scans
- :clock1030: Java Maven POM : parsing complete
- :clock1030: RPMs : parsing complete
- :clock1030: Docker images : parsing complete
- :white_check_mark: npm : parsing complete
- :clock1030: RubyGems : parsing complete
- :clock1030: Windows Nuget, PE : parsing complete
- :white_large_square: PHP Composer

### license detection
- :clock1030: support and detect license expressions
- :clock1030: support and detect composite licenses
- :clock1030: move licenses data set to external separate repository


### additional file information
- :clock1030:  File classification. For now, flags are returned with each file.
***


# Beyond

### Scan summarization
- :white_large_square: summarize and aggregate data

### packaged code metadata details scans
- :clock1030: Python
- :clock1030: CRAN
- :clock1030: Debian
- :white_large_square:  Plain packages

### license detection
- :clock1030: sync with external sources (DejaCode, SPDX, etc.)
- :white_large_square:  web ui for easier license rules contribution

### copyrights
- :white_large_square: improved detected lines range
- :white_large_square: streamline grammar of copyright parser
- :white_large_square: normalized holders and authors for summarization


### documentation
- :white_large_square:  integration in a build/CI loop
- :white_large_square:  end to end guide to analyze a codebase
- :white_large_square:  hacking guides

### CI integration
 - :white_large_square:  Plugins for CI (Jenkins, etc)
 - :white_large_square:  Integration for CI (Travis, Appveyor, Drone, etc)
 - :clock1030:  Integration / webhooks for Github, Bitbucket

### Package mining and matching
- :clock1030: exact matching
- :clock1030: attribute-based matching
- :clock1030: fuzzy matching
- :white_large_square:  peer-reviewed meta packages repo
- :white_large_square:  basic mining of package repositories
- :white_large_square:  NVD and CVE lookups

### Misc
- :white_large_square:  Crypto code detection

### Data exchange
- :clock1030: native support for ABC Data
- :white_large_square:  SPDX data conversion #338

### core features
- :white_large_square:  transparent archive extraction (as opposed to on-demand with `extractcode`)
- :white_large_square:  support scan pipelines to organize more complex scans
- :clock1030: .scancode configuration file for exclusions, defaults, scan failure conditions, etc.
- :clock1030: scan baselining, delta scan and failure conditions (such as license change, etc)
- :clock1030: dedupe and similarities to avoid re-scanning. For now identical files are scanned only once.
- :white_large_square:  logging

### packaging
- :white_large_square:  simpler installation, automated installer

### packaged code and dependencies support
- :clock1030: Java Maven POM.XML files, Ivy, Graddle, etc.
- :clock1030: RPMs
- :clock1030: debs
- :clock1030: Windows Nuget, PE
- :clock1030: Gems
- :clock1030: Perl, CPAN
- :clock1030: npm and other JavaScript (jspm, bower, etc.)
- :clock1030: Python
- :clock1030: Go : parsing complete for Godep
- :clock1030: Docker images
- :clock1030: PHP
- :clock1030: AttributeCode and ABC Data
- :white_large_square: other Linux distro packages

### source code support
- :clock1030: symbols : parsing complete
- :clock1030: metrics 
- :white_large_square: classification

### compiled code support
- :clock1030: ELFs : parsing complete
- :clock1030: Java byte code : parsing complete
- :clock1030: Windows PE : parsing complete
- :clock1030: Mach-O : parsing complete
- :white_large_square: Dalvik/dex

***

# Completed features
- :white_check_mark: exact license detection
- :white_check_mark: copyright detection
- :white_check_mark: archive extraction with `extractcode`
- :white_check_mark: simple command line with outputs in:
 - :white_check_mark: JSON compact and pretty
 - :white_check_mark: plain HTML tables, also usable in a spreadsheet 
 - :white_check_mark: fancy HTML 'app' with a file tree navigation, and scan results filtering, search and sorting
- :white_check_mark: provide basic file information in results (size, type, etc.)
- :white_check_mark: common model for packages data
- :white_check_mark: basic support for common packages format
- :white_check_mark: scan summaries
- :white_check_mark: improved scans GUI now as its own project: https://github.com/nexB/aboutcode-manager 
- :white_check_mark: multithreaded scans with timeout and memory quota
- :white_check_mark: SPDX output


