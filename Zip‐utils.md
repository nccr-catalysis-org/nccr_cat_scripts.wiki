Functionalities concerning zip, tar, and rar files particularly with regards to Zenodo datasets.

## A note on rar files
Extracting rar files requires an external tool (unrar). This is often available by default in your operating system. If it is not available and the program ecounters a rar file, it will raise an error, and suggest you to look at the installation instructions here below.
### Installing unrar
For Linux, use your package manager, for Ubuntu / Debian:
```
sudo apt install unrar
```
For Mac OS:
```
Ubuntu / Debian
```
For Windows, download the executable [here](https://www.rarlab.com/rar/unrarw64.exe) and place it your PATH (same as described in solution 2 of [Troubleshooting: 'pip' command not found (Windows)](https://github.com/nccr-catalysis-org/nccr_cat_scripts/blob/master/README.md#troubleshooting-pip-command-not-found-windows)

## Recursive extraction

The function `extract_recursively(path)` takes a filepath and extracts everything that can be extracted, recursively. It ignores system files such as "\_\_MACOSX" and ".DS_Store".

If the filepath is a folder, it will look for zip files anywhere in that folder or subfolders. If the zip files contains zip files, those will be extracted too.

If the filepath is a .zip file (e.g. a Zenodo dataset downloaded), it will extract its content and look for zip files within it.

To use the CLI:

```
zip-utils extract /path/to/extract [--remove-zips]
```

where `/path/to/extract` is the filepath to extract and the optional flag `--remove-zips` removes the zip files after successful extraction.

## Zipping

Use of this function is recommended to upload to Zenodo: just run it on your dataset folder, open the output, and drag everything onto Zenodo. This avoids system files and redundant folder levels.
The function `zip_appropriately(input_path, output_path)` copies files from `input_path` to `output_path` and zips subfolders and places them in `output_path`.

To use the CLI:

```
zip-utils zip /path/to/source/dir /path/to/target/dir
```

## Cleaning

Generally speaking, if using the function `zip_appropriately` to zip, there should be no need to clean up archives, but otherwise the `main_cleaner` function can be used to remove any redundant level and any system file.

To use the function:
use either `main_cleaner(input_filepath, output_filepath=output_filepath)` to obtain the cleaned zip file at `output_filepath` or `main_cleaner(input_filepath, in_place=in_place)` to overwrite the input file.

To use the CLI:

`zip-utils clean /path/to/file --output-filepath /path/to/output` or `zip-utils clean /path/to/file --in-place`