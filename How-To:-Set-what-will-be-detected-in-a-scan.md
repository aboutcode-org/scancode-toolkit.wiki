ScanCode allows you to scan a codebase for license, copyright and other interesting information that can be discovered in files. The following options are available for detection when using ScanCode Toolkit:

| Syntax Option   | Clue/Information                      |
|-----------------|---------------------------------------|
| -c, --copyright | Scan for copyrights. [default]        |
| -l, --license   | Scan for licenses. [default]          |
| -p, --package   | Scan for packages. [default]          |
| -i, --info      | Scan for files information. [default] |
| --email         | Scan for emails.                      |
| --url           | Scan for urls.                        |

The following examples will use the ```samples``` directory that is provided with the [ScanCode Toolkit code](https://github.com/nexB/scancode-toolkit/tree/master/samples). All examples will be saved in the html-app format, which is a dynamic, interactive html page. The other formats options are a JSON file and a static html file. See [How-To: Run a scan](https://github.com/nexB/scancode-toolkit/wiki/How-To:-Run-a-scan) for more information. 

## Scan for all clues:

To scan for licenses, copyrights, urls, emails, package information, and file information

    ./scancode -clip --email --url --format html-app samples samples.html


## Scan for license and copyright clues:
    
    ./scancode -cl --format html-app samples samples.html

## Scan for emails and URLs:

    ./scancode --email --url --format html-app samples samples.html

## Scan for package information:

    ./scancode -p --format html-app samples samples.html

## Scan for file information:
   
    ./scancode -i --format html-app samples samples.html

## To see more example scans:

    ./scancode --examples