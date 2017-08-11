# New Minor Version Releases

New minor versions of Mukurtu typically come out every 8-12 weeks. We try to have a freeze period of about two weeks to allow for other users to test and give feedback before release.

## Next Release: Mukurtu 2.0.8, Late August 2017

Mukurtu 2.0.8 is in development and is scheduled to include the following:

* Added an initial beta implementation of Mukurtu Taxonomy Records, a system that provides the ability to enhance taxonomy terms with additional content
* Added the “Person” content type, which can be used as a taxonomy record, to provide additional metadata about a specific person
* Added a media content warning system, used to display warnings before displaying potentially sensitive or graphic media
* Changed default Search API configuration to better handle some UTF-8 characters
* Added the “People” field to all Scald media types
* Consolidated the display of Scald atom metadata to streamline atom creation
* Added pagination for dictionary word lists
* Stopped displaying the “Author” field (Mukurtu username) to users without edit permission, when viewing digital heritage items
* Added an option in community/protocol items to hide or limit the membership list display
* Improved the dependency handling and messaging of the Zip batch importer
* Improved the default display of taxonomy term pages
* Fixed Google Maps configuration issue
* Fixed a bug that caused the community/protocol “Do not show on registration page” option to not work in some cases
* Fixed a bug which caused the Scald library to not load in some cases
* Fixed a bug which would allow DH items to reference deleted collections
* Fixed a bug where users who had permission to create a book page were not being presented with the option to do so
* Fixed a bug where the old style media player was being displayed by default in the dictionary
* Fixed a bug which prevented adding multiple media items to a single book page
* Removed the “Digital Heritage Count” facet from the collection browse page 
* Updated Drupal and contrib modules

Questions or comments regarding the new release can be submitted as an [issue](https://github.com/MukurtuCMS/mukurtucms/issues/new) or by email to [support@mukurtu.org](mailto:support@mukurtu.org).
