# Importing
To use the functions in your own scripts, import as follows:

```from nccr_cat_scripts import [module name]```

where `[module name]` is any of the modules documented below (zip_utils, tabular_utils).

# Command Line Interface (CLI)
Every module can be called in the command line. Generally this is just the module name but where "_" has been replaced with "-".
Then a command needs to be given to specify what function to run. You can see which commands are available by running 

```module-name --help```
or
``` module-name -h```

or by reading the section of this documentation that concerns that module.
If you do not know how to use a command you can run

`module-name [command] --help` or `module-name [command] -h`

or check this documentation.

# Logging
There are 5 levels of logging: debug, info, warning, error, and critical. Every message starts by telling you what level of logging it belongs to.

The default logging level is "INFO" but you can set it to a different level also in the CLI by using:
```
module-name -l [DEBUG|WARNING|ERROR|CRITICAL] [command] [options]
```

The recommended use is with "WARNING" if the default "INFO" provides excessively verbose output. Higher levels are discouraged.

# A general point on processing
A lot of operations in this module can be performed either in place or providing a destination. If the operation is performed on a file, inplace overwrites the file while destination creates a processed file - whatever the processing is - at the destination. For folders, inplace acts on the files in the folder and its subfolders recursively (i.e. further down the folder tree) , while providing a destination produces a copy of the desired folder and its subfolders recursively where the files that match the appropriate characteristics (extension or specific details of the content) have been processed.

# Autocompletion (optional)
If you want, you can obtain autocompletion with tab as with any command in your command line. This is not necessary but it can make your use of the CLI easier/quicker.
To do so, if you are using Linux or MacOS:
* run `pip install -e .["completion"]` in the repository folder
* open `~/.bashrc` (Linux) or `~/.zshrc` (macOS) and add this block:
```
if command -v register-python-argcomplete > /dev/null 2>&1; then
    NCCR_CMDS=$(python3 -c "from importlib.metadata import distribution; print(' '.join(ep.name for ep in distribution('nccr_cat_scripts').entry_points))" 2>/dev/null)
    if [ -n "$NCCR_CMDS" ]; then
        # If running in Zsh, enable bash-compatible completion mode
        if [ -n "$ZSH_VERSION" ]; then
            autoload -U bashcompinit && bashcompinit
        fi
        
        eval "$(register-python-argcomplete $NCCR_CMDS)"
    fi
fi
```
* Restart your terminal or run `source ~/.bashrc` (Linux) or `source ~/.zshrc` (macOS) after having added the block.

For Windows:
* Option 1: install Windows Subsystem for Linux (WSL) via PowerShell: wsl --install, then run in WSL the instructions for Linux (cf. above)
* Option 2: Ensure that the nccr_cat_scripts folder is in your System PATH (which in turn usually looks like `C:\Users\<User>\AppData\Roaming\Python\Python3xx\Scripts`). File paths will automplete but flags (e.g. `--process`) will not