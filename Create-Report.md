To create a self-contained igv.js webpage from an existing igv.js webpage, use the create_report.py script.

`python create_report.py <filename>` where filename is the path to the igv.js html file.

The file must also contain the comment line `<!-- start igv report here -->` within a script tag in the webpage. Directly below this comment line, a variable called "data" will be created which will contain all of the data URIs used in the webpage. All igv.js properties that access external files will be changed to reference data URIs within the data object. Note that only the properties below the comment line will be affected.

This will generate a new self-contained html page that can be run with igv.