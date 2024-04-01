# Description

Functions for manipulation of headers contained in <a href="https://github.com/EranOfek/AstroPack/wiki/AstroHeader">AstroHeader</a> and <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> objects.

# Functions

* imProc.header.writeCSVforBulkInjection - dump a stack of <a href="https://github.com/EranOfek/AstroPack/wiki/AstroHeader">AstroHeaders</a> to a CSV file 

# Selected examples

```matlab
% get a column list for a particular DB table 'Table': 
ColumnList = Obj.getListOfTableColumns(Table); % Obj is of db.AstroDb
% dump a stack of AstroHeader objects 'AH' matching the list of 'ColumnList' to a CSV file 'HeaderFileName'
imProc.header.writeCSVforBulkInjection(AH, HeaderFileName,'Filter',true,'FilterList',ColumnList);
```