# garden-modules

This is the repository for modules with the
[garden](https://github.com/amyy54/garden) utility.

## Disclaimer

Garden, and the accompanying research paper, were completed under a Research
Experiences for Undergraduates (REU) program, with funding from the National
Science Foundation (NSF).

## Layout

Modules are grouped into categories that are then run with Garden. Modules are
just Dockerfiles with the appropriate importing/building steps required to get
the program running. The dockerfile must be called `<module>.Dockerfile`, which
is then parsed accordingly by the `meta.json` file in the category directory.
The meta file in the category stores all information about the modules it
contains, including the commands that need to be run, additional paramters, and
the sha256 hash of the Dockerfile itself. A level up, we get to the main
`meta.json` file, which stores information about the categories and the hash for
each category's meta file.

The paramter most often used for modules is the `<TARGET>` parameter, which will
be replaced with the hostname/IP address supplied by the user. Additional,
module-specific, paramters can be put in as well by surrounding the key name
with angle brackets. For example, the Shodan module has the `api_key` parameter,
which is put into the command as `<api_key>`. To enter this into the program, a
user simply needs to supply the `modargs` argument, with the following syntax:
`net/shodan-api_key=key`.

## Contribution

To make contributions, make a pull request with the new/edited Dockerfile, and
update the hash in the corresponding category. Do **NOT** update the hash for
the main `meta.json`. This will be updated when the PR is finalized.

If any modifications are made to the tools imported as modules, the license for
the tool will need to be included in the repository named as `<module>.LICENSE`.
