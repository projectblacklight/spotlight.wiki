## What is Spotlight?

Spotlight is open-source software that enables curators, librarians, and other content experts to easily build feature-rich digital exhibits and collection-focused websites using materials from a digital repository, uploaded content, or a combination of both.

Institutions use Spotlight in many ways, including:
- As a digital companion to a physical exhibit
- To highlight the work of a department
- For classroom projects and student-curated exhibits
- To document recurring conferences
- To publish a catalog raisonné or other evolving scholarly resource
- Creative uses abound!  

Spotlight is designed to be:

- **Full-featured** — Curators can create rich exhibit sites that include interpretive content, custom pages, item-level metadata, and robust search and browse functionality.

- **Self-service** — Exhibits can be created and maintained by librarians, curators, archivists, and others without requiring web development expertise.

- **Integrated** — Spotlight can connect directly with institutional repositories, enabling seamless inclusion of digital objects and metadata.

- **Flexible** — Exhibits can vary greatly in size, scope, and complexity, allowing creators to tailor sites to their collections and goals.

## Why Spotlight?

Many institutions manage significant digital collections but lack flexible, sustainable tools for showcasing them.

On one end of the spectrum, general institutional websites allow staff to publish blog posts or static pages. While useful, these formats typically do not support deep exploration of collection materials or integrated metadata display.

Some institutions offer “mini-exhibit” functionality within their websites. These can be effective but often require substantial effort to build and may limit searching, browsing, or contextual display of item metadata.

On the other end, fully custom digital collection sites can powerfully showcase materials, but they often require dedicated development resources and long timelines.

Spotlight was developed to fill this gap: providing a cost-effective, sustainable way for institutions to create rich, searchable digital exhibits without requiring custom development for each project.

See [Spotlight History](https://exhibits.stanford.edu/exhibits-documentation/about/spotlight-history) for more information about the platform's development.

## Spotlight Accessibility

Spotlight strives to meet WCAG 2.0 Level AA guidelines in its core codebase. However, overall accessibility depends on how Spotlight is implemented and how exhibit content is created.

Accessibility may vary based on:
* Local customizations to the Spotlight application
* The accessibility of integrated systems (such as image viewers or media players)
* How exhibit content is authored and maintained

To create accessible exhibits, content creators should:
* Use clear and consistent heading structures
* Provide alternative text or captions for images
* Use descriptive link text
* Ensure embedded media (e.g., video, audio) is accessible

We recommend testing exhibits using tools such as WAVE or other accessibility checkers, and reviewing content regularly to maintain accessibility over time.

## Spotlight Functional Overview

Spotlight is a plug-in for [Blacklight](https://github.com/projectblacklight/blacklight), an open source, Ruby on Rails Engine that provides a basic discovery interface for searching an Apache Solr index.

![spotlight-stack-diagram](https://cloud.githubusercontent.com/assets/96776/6835506/729b07b6-d2f8-11e4-9482-3120f96b3206.png)

Like most Rails applications a Spotlight application is backed by a relational database for data persistence. In addition, Solr is used to index metadata for search and browse functionality provided by [Blacklight](https://github.com/projectblacklight/blacklight). More information about Solr can be found on [the Blacklight wiki](https://github.com/projectblacklight/blacklight/wiki/Solr-Configuration). There are multiple ways of adding resources to Spotlight, including the option to add a custom indexing pipeline to connect a local repository to your Spotlight application. See the [Resource Scenarios wiki page](https://github.com/projectblacklight/spotlight/wiki/Resource-Scenarios) for more information about adding resources to a Spotlight application.