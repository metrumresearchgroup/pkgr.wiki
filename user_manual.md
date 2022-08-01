# Pkgr Manual

## Commands and Flags
All `pkgr` commands follow the format `pkgr <command> <flags>`

### Commands and Subcommands
`pkgr` or `pkgr --help`
* Prints a list of top level pkgr commands

`pkgr plan`
- Displays information about what pkgr would do if you were to run `pkgr install`

`pkgr install`
- Installs packages according to the specifications set in the configuration file.

`pkgr clean`
- Top level command for "cleaning" operations.
- Subcommands:
  - `pkgr clean cache`
    - Removes the cache of downloaded packages (source/binary files) for the repos listed in the configuration file.
  - `pkgr clean pkgdbs`
    - Removes the saved package databases for repos listed in the configuration file
  - `pkgr clean --all`
    - Pass the `--all` flag to `pkgr clean` as a shortcut to run both `pkgr clean cache` and `pkgr clean pkgdbs`

`pkgr inspect --deps`
- Prints detailed information about the installation plan pkgr would execute on a `pkgr install` -- provides insight into how pkgr determines dependencies. Must pass the `--deps` flag, or this becomes equivalent to `pkgr install`
- Additional flags may be passed for more information on dependencies 
    * `--installed-from`: show package installation source.
    * `--reverse`: show full recursive dependency tree
    * `--tree`: show full recursive dependency tree.

`pkgr add [package name]`
- Adds the given package to the config file. Does not check if package is available on any repos, and does not set any customizations.
    - The `--install` flag may be passed to install packages. It may install other packages other than those specified in the add command.

`pkgr remove [package name]`
- Removes the given package from the config file, if it is there.

`pkgr completion`
- generate the autocompletion script for the specified shell
- Accepts `bash`, `powershell`, `zsh`, and `fish` as a parameter 

```
pkgr completion bash 

#Example Output from the start of the generated script
# bash completion V2 for pkgr                                 -*- shell-script -*-

__pkgr_debug()
{
    if [[ -n ${BASH_COMP_DEBUG_FILE:-} ]]; then
        echo "$*" >> "${BASH_COMP_DEBUG_FILE}"
    fi
}
``` 

`pkgr experiment`
- experiment with the cli

`pkgr load`
- Checks that installed packages can be loaded. 
- Can be used as a sanity-check 

`pkgr run`
- runs R with all the settings/environment that pkgr will use when installing R packages.

#### Universal Flags (can be applied to any command)
* `--config [path]`: Path to the `pkgr.yml` file, if not `./pkgr.yml`.
* `--preview`: Enable preview mode [[ unclear on what this does ]]
* `--library [path_to_directory]`: Set location for packages to be installed.
* `--debug`: Enable debug mode (developer only).
* `--logjson`: log as json
* `--loglevel [info/debug/trace]`: Set the log level to "info", "debug", or "trace".
* `--update` or `--update=false`: Set pkgr to update outdated packages it finds in the user's library.
* `--no-update`: don't update installed packages.
* `--no-rollback`: Disable rollback
* `--no-secure`: disable TLS certificate verification
* `--threads [number]`: Set pkgr to use up to the specified number of threads.
* `--strict` or `--strict=false`: Enable or disable strict mode (see [strict mode](#strict-mode))
* `--help`: List information about a command.

## pkgr.yml Configuration Options
**Important Note:** Any flags supplied to the command line will overwrite equivalent settings set in the configuration file.

### The following item MUST be set at the top of your configuration file:
```
Version: 1
```

### The following items can be set ONLY in the configuration file:
* Packages to install (required)
  - Yaml syntax:

  ```
  Packages:
    - <package_name1>
    - <package_name2>
    - dplyr
  ```
* Repositories to use (required)
  - Repos must be named and a URL to the repository must be provided.
  - Unless otherwise configured, pkgr will use Repos in the order listed when searching for packages installation files for an individual package.
  - Yaml syntax:

  ```
  Repos:
    - <repo_name>: "<repo_url>"
    - CRAN_Micro: "https://cran.microsoft.com/snapshot/2018-11-18"
  ```
* How to treat "Recommended" Packages in dependencies
  - Decides whether or not to ignore Base-R "Recommended" packages when calculating
  package dependencies.
  - For more details, see the section on [Base and Recommended packages](#r-base-and-recommended-packages).
  - Yaml syntax:

  ```
  NoRecommended: <true/false>
  ```
  - Default: false
* Customizations
  - Package-specific customizations
    - Repository to install a package from
    - Installation type for a package
    - Whether or not to install Suggested dependencies for the package.
    - Yaml syntax:
    ```
    Customizations:
      Packages:
        - data.table:
            Suggests: true
            Type: source
            Repo: CRAN_Micro
    ```
  - Repository-specific customizations
    - Installation type for packages pulled from a repo
    - Whether or not to install Suggested dependencies for packages pulled from a repo
    - Yaml syntax:
    ```
    Customizations:
      Repos:
        - <repo_name as listed in this config file>:
            Type: <source/binary>
        - <repo_name as listed in this config file>:
            Suggests: <true/false>
        - CRAN_Micro:
            Type: source
            Suggests: true
    ```
* Additional Customization Notes
  - From pkgr v2.0.1, there is an [outstanding issue](https://github.com/metrumresearchgroup/pkgr/issues/323) causing package customizations to override relevant repo customizations.

* Libpaths
  - Extra locations (libPaths), in addition to the `Library` field, that pkgr will check when determining what packages are already installed.
  - Use of this feature is not recommended, as environments set up with pkgr ideally have all of their packages managed by pkgr, which will always install to a single directory.
  - Yaml syntax:
  ```
  Libpaths:
    - path/to/lib_path_1
    - path/to/lib_path_2
    ...
    - path/to/lib_path_n
  ```
* Description 
  - This feature parses a DESCRIPTION file and all of the dependencies will be added to the install plan. The path to the DESCRIPTION needs to be specified in the YAML.
```
Descriptions:
  - {path}/DESCRIPTION
```
* Tarballs
  - It is also possible to install packages through unpacking a tar file by specifying it in the YAML. For the packages being installed via this method, do not list them under the listed packages. 
```
   Tarballs:
- {path}/{package_name}.tar.gz
```
* Rpath
  - Path to the `R` installation that pkgr should use. Useful for environments where `R` is not on the PATH, or where user needs their package to use non-default version of `R`.
  - Yaml syntax:
  ```
  Rpath: path/to/R
  ```
  - Note: should be a path to the R executable. E.g. Unix: `/opt/R/3.6.1/bin/R`, Windows: `<path>/R.exe`
* Cache directory
  - Directory to use for storing cached files files
  - Folder must exist
  - Yaml syntax:
  ```
  Cache: <path_to_desired_folder>
  ```
* Logging Output
  - Settings for logging output.
  - Yaml syntax:
  ```
  Logging:
    all: <path_to_file>
    install: <path_to_file>
    overwrite: <true/false>
  ```
  - These configuration options are slated for rework, but for now, they behave as described below:
    * Setting: `all: x.log`
      * `pkgr install` logs to x.log when `install=y.log` is not set.
      * `pkgr clean --all` logs to x.log
      * `pkgr inspect` logs to x.log
      * `pkgr clean cache` and `pkgr clean pkgdbs` do NOT log to x.log
      * `pkgr plan` does NOT log to x.log
    * Setting: `install: y.log`
      * `pkgr install` logs to y.log (and only to y.log)
    * Setting: overwrite: `true`
      * Logs are overwritten every time a new pkgr command is run.
      * If false, logs are appended to every time a new pkgr command is run.

* Lockfile settings
  - Pkgr includes partial support for using pkgr in conjunction with "lockfile-creating packages". The currently-supported packages are `packrat` and `renv`.
  - When `Lockfile` is specified and a `Type` is given, pkgr will install packages to an appropriate directory structure for the "lockfile-creating package" (`Type`) specified. Pkgr will create such directories as needed.
    - For example, if `Lockfile` is specified with `Type: renv`, pkgr will install packages to `<directory_of_pkgr.yml>/renv/library/R-<R version>/<operating_system_version>/`.
  - The `Lockfile` setting should not be used with the `Library` setting -- use one or the other.
  - Yaml syntax:
  ```
  Lockfile:
    Type: [packrat/renv]
  ```

### The following items are configurable statically in the yml file or dynamically via the command-line.
* **Note:** Command-line flags will always overwrite the configuration in the yaml file.

* Library (directory) to install packages to
  - Yaml syntax
  ```
  Library: <path_to_directory>
  ```
  - Default: None (either this setting, or `Lockfile Type` _must_ be set.)
* Update settings (should pkgr attempt to update outdated packages?)
  - Yaml syntax
  ```
  Update: <true/false>
  ```
  - Default: `false`
* Logging level
  - Yaml syntax
  ```
  Loglevel: <info/debug/trace>
  ```
  - Default: `info`
* Installation of “Suggested” packages config
  - Yaml syntax
  ```
  Suggests: <true/false>
  ```
  - Default: `false`
* Number of threads to use
  - Yaml syntax
  ```
  Threads: <number_of_threads>
  ```
  - Default: Number of threads available on system
* Strict mode enabled/disabled
  - Yaml syntax
  ```
  Strict: <true/false>
  ```
  - Default: `false`

## Default Settings
Below are the default settings for non-required pkgr configurations.
  * Debug mode: disabled
  * Preview mode: disabled
  * Strict mode: disabled
  * Loglevel: “info”
  * Rpath: “R”
  * Threads: Number of threads available on system
  * Cache: User cache directories
  * Install suggested packages: false
  * Update outdated packages: false
  * Src/binary configurations: System defaults (bin for Mac/Windows, src for Linux)
  * NoRecommended option: false (see [details](#r-base-and-recommended-packages))

## Features
### Strict Mode
When strict mode is enabled, pkgr will refuse to run if unless the following conditions are satisfied:
* The library defined in pkgr.yml must exist.

### Rollback Feature
If any packages fail to install during a `pkgr install` command, pkgr will attempt to rollback
the user's specified `Library` to its previous state, removing any installed packages and reverting
any updated packages.

## Special Behaviors
### R Base and Recommended Packages
pkgr maintains a list of the packages that ship with a standard installation of R.
These packages can be one of two types:
  - **base**: `base` packages are _always_ shipped an installation of R itself and are specific
  to that R version. Base packages are not available in CRAN and are only updated
  when a new version of R is released.
  - **recommended**: `recommended` packages are similar to `base` packages in their importance,
  but are not automatically included in every R installation. Unlike `base` packages,
  `recommended` packages _are_ available on CRAN and can be updated between releases
  of R.

Since `base` packages are inherent to your version of R, pkgr will never try to
install or update base packages.

As for `recommended` packages, pkgr will follow the below rules:
* A `recommended` package listed under the `Packages` section of `pkgr.yml` will
_always_ be treated like any other package. That means it will be installed to
`Library` if not already present, and it will be
either updated or flagged as outdated (depending on your other settings) if a newer version is found.
* A `recommended` package that is detected as a dependency of another package, but
is NOT listed under the `Packages` section of `pkgr.yml`, will be treated differently
depending on the `NoRecommended` setting in `pkgr.yml`.
  * `NoRecommended: false` (default): The `recommended` package in this scenario
  will be treated like any other package.
  * `NoRecommended: true` The `recommended` package in this scenario will
  be ignored (not installed/updated).
