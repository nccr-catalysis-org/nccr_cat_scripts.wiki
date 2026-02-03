Functionalities concerning text-encoding.
Since UTF-8 is the main standard, all encodings are converted to UTF-8.

## CLI
The only command for this module is "convert". 

You can convert an individual file or all files of a subset of formats within a folder recursively. For instance:
```
text-enc convert /folder/file --inplace  # converting a single file overwriting its content
text-enc convert /folder/subfolder --inplace  # converting all files in subfolder overwriting their content
```

When converting files, the destination can be a filepath or a folder. In the latter case the string "_utf8" will be inserted just before the file extension
```
text-enc convert /folder/file.txt --destination /another/folder/file_converted.txt # the UTF-8 file is written at the desired destination
text-enc convert /folder/file.txt --destination /another/folder # the UTF-8 file is written at /another/folder/file_utf8.txt
```
When converting all files within a folder, if the destination is not provided and inplace is not set, the name of the original folder with the addition of "_utf8" is used.
```
text-enc convert /folder/subfolder # the structure of /folder/subfolder is reproduced, with UTF-8 files, at /folder/subfolder_utf8
```
The option `--formats` allows to provide a comma-separated list of formats to convert. The default is "txt".
```
text-enc convert /folder/subfolder --inplace --formats dat,txt # Conver both .txt and .dat.
```
The option `--enc` allows to provide the encoding, if known or consistent. If possible, it is better to use this option: not only it makes the conversion faster, but it makes it more robust. This is because if no encoding is provided, the code tries with several encodings and verifies that it does not get any character other than latin, latin extended, greek, and scientific symbols. If your text includes other scripts (e.g. cyrillic) it is extremely important that you select the encoding.

## Python usage
The main outward-facing functions are:
```
process_file(filepath, enc=None, inplace=None, dest=None)
process_recursively(path, formats=None, enc=None, inplace=False, dest=None)
```