# nypl_marc_export

This repository contains the `nypl_marc_export` plugin. This is an NYPL-specific port of the [NYU MARCXML export plugin](https://github.com/NYULibraries/nyu_marcxml_export_plugin), meant to work with ArchivesSpace 4.2.

## Setup

To attach this plugin to an instance of ArchivesSpace, it needs to be copied to the `plugins` directory and the following code needs to be added to the `config/config.rb` file:

```
# Add the new plugin onto the end of your plugin list
AppConfig[:plugins] = [ ... pre-existing plugins ... , 'nypl_marc_export']
```
