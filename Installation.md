As of version 5.0, t2t comes with a makefile. You can use it or follow the instructions below. You may need to be root to install t2t. It should work "as is" out of the box.

### External Perl Modules

Starting with version 6.0 `t2t` relies on three external modules to parse Excel, OpenOffice, and CSV files. The modules are:

*   [Spreadsheet::ParseExcel](https://metacpan.org/pod/release/SZABGAB/Spreadsheet-ParseExcel-0.32/lib/Spreadsheet/ParseExcel.pm)
*   [Spreadsheet::ReadSXC](https://metacpan.org/pod/release/TERHECHTE/Spreadsheet-ReadSXC-0.20/ReadSXC.pm)
*   [Text::CSV_XS](https://metacpan.org/pod/release/HMBRAND/Text-CSV_XS-0.34/CSV_XS.pm)

`t2t` will continue to parse ASCII delimited files without these modules installed. These modules can all be installed from [CPAN](https://www.cpan.org/). Installing [Spreadsheet::Read](https://metacpan.org/pod/distribution/Spreadsheet-Read/Read.pm) will install all three modules that `t2t` uses.

### You Have Root Access

1.  cd to the t2t installation directory
2.  sudo make

### No Root Access

1.  Copy the T2t directory to a directory. Edit your environment variable PERL5LIB to contain the parent directory of the T2t directory
2.  Copy t2t.pl to your personal bin directory (e.g. `/Users/steve/bin`) and rename it to t2t
3.  Copy t2t.rc to $HOME/.t2trc
4.  Copy t2t.1 to your personal man directory.