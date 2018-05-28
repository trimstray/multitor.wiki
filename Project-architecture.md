### Welcome to the Multitor wiki! 

You can [file an issue](https://github.com/trimstray/multitor/issues) about it and ask that it be added.

---

The project structure looks as follows:

```bash
|-- LICENSE.md                 # GNU GENERAL PUBLIC LICENSE, Version 3, 29 June 2007
|-- README.md                  # this simple documentation
|-- CONTRIBUTING.md            # principles of project support
|-- .gitignore                 # ignore untracked files
|-- .travis.yml                # continuous integration with Travis CI
|-- setup.sh                   # install multitor on the system
|-- bin
    |-- multitor               # main script (init)
|-- doc                        # includes documentation, images and manuals
    |-- man8
        |-- multitor.8         # man page for multitor
|-- etc                        # contains configuration files
|-- lib                        # libraries, external functions
|-- log                        # contains logs, created after init
|-- src                        # includes external project files
    |-- helpers                # contains core functions
    |-- import                 # appends the contents of the lib directory
    |-- __init__               # contains the __main__ function
    |-- settings               # contains multitor settings
|-- templates                  # contains examples and template files
    |-- haproxy-template.cfg   # example of HAProxy configuration
    |-- polipo-template.cfg    # example of Polipo configuration
```