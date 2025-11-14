# Purpose

## Version 5.2.0

## Version 5.0.0
From September 2024 to February 2025 a group of Stanford developers and a UX designer worked to significantly upgrade Spotlight, resulting in a series of 4.x releases and a 5.0.0 release. The results of this effort were also documented in a [Spotlight Community Demo video](https://www.youtube.com/watch?v=8oLzXYl9zZY) and a [Spotlight at Stanford Demo video](https://www.youtube.com/watch?v=4vS55hcdxMY). Improvements achieved as part of that work include:

### Exhibit Creator Experience
* Added support for the controlled vocabulary list used for exhibit tags 
* Fixed an issue with the exhibit CSV exporter so that custom fields data can be uploaded
* Improved the metadata configuration table by labeling the type of field
* Changed the heading icon in the block editor
* Added the ability to select a specific image area for the “Item Row”, “Item Grid”, “Item Carousel”, and “Item Slideshow” widgets
* Added support for Google Analytics 4
* Added date range controls to the analytics reporting dashboard
### Accessibility Improvements
* Support for adding alt-text to embedded images to the “Uploaded Item Row”, “Item Row”, “Item Carousel”, “Item Slideshow”, and “Item Grid” widgets
* Added a new accessibility page to the dashboard displaying a report on the status of alt text completion per page in an exhibit
* Improvements to color contrast and tab order
### Maintenance & Sustainability
* Improvements to the build and testing process
* Blacklight 8 support, including areas of code rewritten to use ViewComponents
* Bootstrap 5 support
* Rails 8 support
* Support for Propshaft
* Support for the modern Rails JavaScript ecosystem
* Replace functionality provided by outdated javascript libraries and ruby gems
* Improved meta tags (used for social media)
* Bug fixes and documentation improvements
* Created components to make it easier for Spotlight apps to style and customize their header and navbar.
* Fixed issues related to Blacklight Gallery, released 3 new versions