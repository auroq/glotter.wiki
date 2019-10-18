There are two main parts of integrating with glotter.

- [Global Glotter Configuration](Global-Glotter-Configuration)
- [ Directory Level Configuration]( Directory-Level-Configuration)

All of Glotter's global settings are set in a file called `.glotter.yml` using [YAML syntax](https://yaml.org/)
This file can be placed anywhere in the filesystem of your project, but it is recommended to place it at the root.

There are two root level sections

### Settings

Settings are generic global settings.
The following shows what settings are available and their purpose.

#### Acronym Scheme

*Required*
*Format*: `acronym_scheme: "value"`
*Default*: two_letter_limit

##### Description

The acronym scheme determines how the Glotter should handle file names that contain acronyms.

##### Values

`upper` - All acronyms are expected to be upper case.
`lower` - All acronyms are expected to be lower case
`two_letter_limit` - If an acronym is two letters or less and the project naming scheme is pascal or camel, the the acronym is expected to be upper case. Otherwise it is expected lower case.

#### Project Root

*Optional*
*Format*: `project_root: "path/to/root"
*Default*: The directory containing your `.glotter.yml`

##### Description

Project root is the path to the root of your project.
It can be absolute or relative from the path of the `.glotter.yml`.
This is used as the root directory when scanning the filesystem for scripts and tests.

#### Source Root

*Optional*
*Format*: `source_root: "path/to/root"
*Default*: the value of `project_root`

##### Description

Source root is the path to the directory containing all of the scripts to run execute with Glotter.
It can be absolute or relative from `project_root`.

### Projects