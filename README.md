# nypl-aspace-plugins

This repository contains two plugins:
- nypl_marc_export: This is an NYPL-specific port of the [NYU MARCXML export plugin](https://github.com/NYULibraries/nyu_marcxml_export_plugin), meant to work with ArchivesSpace 4.2.
- container_management_labels: This is an NYPL-specific port of the [Dartmouth labels plugin](https://github.com/dartmouth-dltg/container_management_labels) for top containers.

## Setup

To make these to an instance of ArchivesSpace, these two plugins need to be copied to the `plugins` directory and the following code needs to be added to the `config/config.rb` file:

```
# Add the two new plugins onto the end of your plugin list
AppConfig[:plugins] = [ ... pre-existing plugins ... , 'nypl_marc_export', 'container_management_labels']

AppConfig[:container_management_labels_pagesize] = {
    "avery-5164" => {
        "size" => "letter",
        "margin" => "0.5in 0.125in"}
}

AppConfig[:container_management_labels] = [
    {"repository_name" => {
      "checked" => true,
      "disabled" => false}},
    {"resource_title" => {
      "checked" => true,
      "disabled" => false}},
    {"resource_id" => {
      "checked" => true,
      "disabled" => false}},
    {"type" => {
        "checked" => true,
        "disabled" => false}},
    {"indicator" => {
        "checked" => true,
        "disabled" => false}},
    {"institution_name" => {
        "checked" => false,
        "disabled" => false}},
    {"agent_name" => {
        "checked" => false,
        "disabled" => false}},
    {"series_id" => {
        "checked" => false,
        "disabled" => false}},
    {"barcode" => {
        "checked" => false,
        "disabled" => false}},
    {"location" => {
        "checked" => false,
        "disabled" => false}},
    {"location_barcode" => {
        "checked" => false,
        "disabled" => false}}
]

```
