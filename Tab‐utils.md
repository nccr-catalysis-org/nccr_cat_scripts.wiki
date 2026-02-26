Functionalities to check and correct specific recurring issues with tabular data files. It can handle csv, tsv, xlsx and - to some extent - xls. 
Formulas within .xls files cannot be read and processed and will be lost if the file is processed. 
Furthermore, with newer versions of pandas, .xls can be read but not written. As such, using xlsx is strongly recommended over .xls. If writing to .xls is necessary, you have to downgrade pandas to <1.5.

The module deals with the following bad practices.
**Padded tables:** tables padded with empty space around them reduce machine readability.
**Trailing spaces:** cells with text with trailing spaces or spaces at the beginning can reduce machine readability.
**Multiple tables:** sheets containing more than one table reduce machine readability. The module uses empty columns and rows to detect and process multiple tables in a sheet. For the moment, only vertically or hortizontally split multiple tables are treated. Presence of both directional splits may be implemented later.

## CLI
The CLI command for tabular utils is `tab-utils`. This must be followed by a command: either `check`, `process`, or `convert`.
Both commands need a positional argument "source" which can be either a file or a folder. In the latter case, it will act on all files within the folder and recursively in its subfolders.

Examples:
```
tab-utils check --strip-unpad file.xlsx
tab-utils check --strip-unpad folder
tab-utils check --multi-table folder
tab-utils process --stip-unpad folder --inplace
tab-utils process --stip-unpad folder --destination folder_processed
tab-utils process --vsplit-tables file.xls --out-format xlsx
tab-utils convert --out_format --destination file.xlsx --
```

### Check options
You will need to select one and only one of these options.
```
--unpad-only  # only check for padded tables
--strip-text  # only check for spaces at the beginning or the end of the cell value
--strip-unpad  # check for both of the above
--multi-table  # check for potential multi-table sheets
--reading-info # detect how many levels of labels there are and print to screen one-line reads to add to README
```
### Process options
```
--unpad-only  # only unpad the tables. NB: xls would lose their formulas
--strip-text  # only strip the cell value
--strip-unpad  # perform both of the above
--vsplit-tables # split vertically-stacked tables (more details below)
--vsplit-into-two-columns-tables  # split vertically-stacked tables into two columns tables (more details below)
--hsplit-tables  # split horizontally-stacked tables (more details below)
--split-all-tables  # detect tales in 2 dimensions (NB. read further info below)
--split-to-multiindex  # takes sheet with split tables and rearranges it to make it readable as a multiIndex
--multiindex-fix-missing-cells  # if a multiIndex sheet is missing repeating cells, rewrites it without missing cells
```

You will also need to provide either `--inplace` to edit files in place or `--destination DESTINATION` to provide either a filename (for files) or a folder.
For the processing of multitables you can provide `--out-format [csv|tsv|xlsx|xls]` to specify the output format.

#### unpad
For xlsx, this preserves the cell color and borders, text formatting (e.g. text color, bold, italic) and particularly **formulas** even if across sheets.
Unfortunately, this is not possible for xls.

#### vsplit-tables
This splits the tables at every empty column. If a table-name header is present above the column headers, it will detect the table name and use it to name the sheets. Examples will be provided soon for more clarity.

#### vsplit-into-two-columns-tables
For any block delimited by an empty column, obtains a series of 2-columns tables. e.g. from columns A,B,C,D => [A,B], [A,C], [A,D]. Examples will be provided soon for more clarity.

#### hsplit-tables
This splits the tables at every empty row. If a table-name header is present above the column headers, it will detect the table name and use it to name the sheets. Examples will be provided soon for more clarity.

### split-all-tables
This detects and splits tables in both dimensions. Nonetheless, the use of vsplit and hsplit is strongly recommended when possible, because they will be faster and more robust. For instance, a full row of empty values in a vertical table will not cause issues with vsplit, but it will lead to the table being split with "split-all-tables". Nonetheless, if you have grids of tables in more than one dimension, this function allows to split them.

### Convert options
The conver command can convert between different formats. Besides relatively trivial conversions such as those between csv and tsv, it can also take the different sheets of an Excel file and save them as individual csv/tsv.
It can also be helpful when unconventional formats contain tabular data with a custom separator (e.g. .txt or .dat with space/semicolon separated data) or with the wrong separator (e.g. csv with semicolon separated data). You just need to provide the separator used in your source file(s). The separator in the output files is hardcoded to be the standard for the format (comma for csv, tab for tsv).

```
--inplace  # to conver in place, i.e. replace the file you are converting
--destination  # where to place a copy of the folder where files have been converted
--out-format  # the desired output format
--in-format  # when working on a folder, only convert folders of this type
--separator # the separator used in tabular data (default is comma for csv, tab for tsv, space for txt and dat)
```

## Python usage
The main forward-facing functions are listed below.

### Checking
The forward-facing functions to check are:
```
check_file(file, extension, check_padding, check_strip)  # the last two are booleans about whether you want to check the padding and the stripping
check_recursively(folder, check_padding, check_strip)
check_multitable_file(file, ext)
check_multitable_folder(folder)
```

### Processing
The main forward-facing functions to process are listed below with some explanation of the arguments.
Keep in mind that while some "outer" functions expect a "destination", many "inner" functions use a "desftfol", i.e. the destination folder, and a "destfbname", i.e. a destination file basename. This is to allow the user to provide either a folder or a file as "destination" to the outer functions or the CLI.

```
unpad_strip_file(file, dest, ext, unpad, strip_text)  # provide dest == file to edit inplace. unpad and strip_text are booleans controlling what you want to perform
unpad_strip_recursively(folder, dest, unpad, strip_text)
vsplit_tables(file, in_format=[extension, optional], out_format=[desired output format, optional], inplace=False, destfol=[destination folder], destfbname=[destination file basename])
vsplit_into_two_colum_tables(file, in_format=[extension, optional], out_format=[desired output format, optional], inplace=False, destfol=[destination folder], destfbname=[destination file basename])
hsplit_tables(file, in_format=[extension, optional], out_format=[desired output format, optional], inplace=False, destfol=[destination folder], destfbname=[destination file basename])
split_tables_file(file, in_format=[extension, optional], out_format=[desired output format, optional], inplace=False, destfol=[destination folder], destfbname=[destination file basename])
split_tables_to_multiindex(file, in_format=[extension, optional], out_format=[desired output format, optional], inplace=False, destfol=[destination folder], destfbname=[destination file basename])
fix_missing_cells_multiindex(file_path, in_format=[extension, optional], out_format=[desired output format, optional], destfol=[destination folder], destfbname=[destination file basename], inplace=False)  # fixes missing cells in a multiIndex
process_recursively(folder, split_func, out_format=[desired output format, optional], destination=None, inplace=False, formats_to_process=[default is csv, tsv, xlsx, xls])  # split func is one of the functions above, the other arguments are described in the lines above
detect_and_read_multiindex(file, in_format=[extension, optional])  # tries to detect the number of levels for columns and index and reads the sheet
```

### Converting
The main forward-facing functions to convert are:
```
convert_file(file, out_format=[desired output format], destfol=[destination folder], destfbname=[destination file basename], inplace=False, sep=[separator in the source file, if not provided it is based on the extension], keep_nontabular=[default is True, which keeps any header non-tabular data as comments marked with #])
process_recursively(folder, convert_file, inplace=False,destination=[destination folder] ,out_format=[desired output format], formats_to_process=[the formats to convert], sep=[the separator used in the source files if not standard])
```
