<section class="container">

<div class="row text-center">

<div class="col">

# t2t - Command Line Options

</div>

</div>

All command line options can be shorted to their shortest unique form (e.g. `-hea` for `--header`). All boolean options also have a negative version, e.g. `--noheader`. Most command line options also have [RC file options](init.html).

</section>

<section class="container">

<table class="table table-striped table-bordered">

<thead>

<tr>

<th>Option</th>

<th>Description</th>

<th>Default</th>

</tr>

</thead>

<tbody>

<tr>

<td>--class [CSS class]</td>

<td>CSS class for all tables</td>

<td>OFF</td>

</tr>

<tr>

<td>--dashes</td>

<td>Ignores a line of dashes</td>

<td>OFF</td>

</tr>

<tr>

<td>--delim [value]</td>

<td>changes delimiter to `value`</td>

<td>tab</td>

</tr>

<tr>

<td>--debug</td>

<td>Turns on debug mode (implies --verbose)</td>

<td>OFF</td>

</tr>

<tr>

<td>--equal</td>

<td>Ensures all rows have the same number of columns</td>

<td>OFF</td>

</tr>

<tr>

<td>--header</td>

<td>Generate a header row (the first row) for each table.</td>

<td>OFF</td>

</tr>

<tr>

<td>--help</td>

<td>prints out the help screen</td>

<td>NONE</td>

</tr>

<tr>

<td>--highlight [column number]</td>

<td>Highlight a column header. Must be used in conjunction with header option</td>

<td>NONE</td>

</tr>

<tr>

<td>--html5</td>

<td>Output in HTML5 mode (--template can override)</td>

<td>OFF</td>

</tr>

<tr>

<td>--id [CSS id]</td>

<td>CSS id for all tables (should be used with --one)</td>

<td>OFF</td>

</tr>

<tr>

<td>--initFilePath [path to initialization file]</td>

<td>Reads in an initialization file from the specified path</td>

<td>NONE</td>

</tr>

<tr>

<td>--limit [number of columns]</td>

<td>Limits the number of columns. Useful for log files</td>

<td>No Limit</td>

</tr>

<tr>

<td>--nbsp</td>

<td>prints a &nbsp; instead of a blank</td>

<td>OFF</td>

</tr>

<tr>

<td>--one</td>

<td>Process the entire input file (or all of stdin) as one table. Any line with out a delimiter is written out as a table line with a row with one data module.</td>

<td>OFF</td>

</tr>

<tr>

<td>--overwrite</td>

<td>Controls if t2t will overwrite existing .html files</td>

<td>ON</td>

</tr>

<tr>

<td>--quiet</td>

<td>quiet mode, silences all messages</td>

<td>OFF</td>

</tr>

<tr>

<td>--squeeze</td>

<td>squeeze out extra fields, i.e. extra delimiters.</td>

<td>OFF</td>

</tr>

<tr>

<td>--skipfields [value]</td>

<td>Skip field `value`. Value is a single positive integer.</td>

<td>OFF</td>

</tr>

<tr>

<td>--style [CSS style]</td>

<td>CSS style for all tables</td>

<td>OFF</td>

</tr>

<tr>

<td>--tablesOnly</td>

<td>generate only HTML for the tables no surrounding HTML</td>

<td>OFF</td>

</tr>

<tr>

<td>--template [path to template file]</td>

<td>Use the specified template file</td>

<td>None</td>

</tr>

<tr>

<td>--title [title]</td>

<td>adds a title to the HTML document</td>

<td>Name of the first file</td>

</tr>

<tr>

<td>--verbose</td>

<td>Turns on verbose mode</td>

<td>OFF</td>

</tr>

<tr>

<td>--version</td>

<td>prints out the current version number</td>

<td>NONE</td>

</tr>

<tr>

<td>--wholeTable</td>

<td>Synonym for --one</td>

<td>OFF</td>

</tr>

</tbody>

</table>

</section>