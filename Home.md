# Overall plans for porting:

* Determine schema for schedule

* Write converter (as build step) to generate schedule HTML from raw data. Presumably from CSV file saved from Excel

* Build step to populate text pages from Markdown source

* Find a suitable long-term domain name

# Immediate Issues

* Current node packages have security warnings. Updating causes errors in start script.

It may make more sense to do a fresh create-react-app, although will probably have to "eject" again to add custom build steps.