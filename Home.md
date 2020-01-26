**t2t** is a [Perl](http://www.perl.com/) script that converts standard ASCII text to XHTML tables. Any text with the delimiter embedded in it is converted to a table. The user can specify any regular [Perl](http://www.perl.com/) expression as a delimiter; the default delimiter is the tab. As a result, t2t can easily transform any spreadsheet saved as tab delimited text to an HTML table. The table ends with either the end of the file or the first line of non-delimited text. All other text is just written to the output file.

           <ul>
                <li>Works on Unix, Windows, and macOS.</li>
                <li>Completely customizable</li>
                <li>Process a whole directory (and all of its subdirectories) with one command</li>
                <li>Convert any delimited file to a HTML source file with a table</li>
                <li>Reads: Text, CSV, Excel, and OpenOffice files</li>
                <li>Handle multiple input "tables" in one text file</li>
                <li>Read from stdin and write to stdout</li>
                <li>Skip a field (do not translate the field to the resulting table)</li>
                <li>Produce a complete HTML source file or only the table portion</li>
                <li>Color the cells (separate colors for the header and the data cells)</li>
                <li>Produce a table displayed as a ledger.</li>
                <li>Published under the MIT license</li>
            </ul>
