*This guide walks you through the process of building and launching your first Spotlight exhibit, from initial concept to public launch. It assumes Spotlight is already installed at your institution and that you have access to an administrator or service contact who can help create your exhibit site.*

## **Before You Begin**

Before diving into Spotlight, invest time in thinking through your exhibit's concept and goals. A clear plan will save significant time during the build.

Ask yourself:

* **Who is this exhibit for?** A general public audience, researchers, students, or a mix?  
* **What story are you telling?** What do you want visitors to understand, learn, or discover?  
* **What materials are you working with?** Are your items already digitized and described? Are there any rights or access restrictions?  
* **What does success look like?** A course supplement? A launch tied to a physical exhibit? An ongoing collection showcase?

You don't need perfect answers, but having rough ones will guide every decision you make in the steps ahead. 

Accessibility should be considered throughout the exhibit-building process, not just before publication. Spotlight strives to meet WCAG 2.0 Level AA guidelines in its core codebase. However, overall accessibility depends on how Spotlight is implemented locally and how exhibit content is created. See the [Accessibility Review](https://github.com/projectblacklight/spotlight/wiki/Your-First-Spotlight-Exhibit:-A-Quick-Start-Guide#accessibility-review) section below for guidance on creating accessible content.

> **Tip:** Browse a few published [Spotlight exhibits at other institutions](https://wiki.lyrasis.org/display/SPOTLIGHT/Institutional+Spotlight+Sites) before you start building your own. Notice what draws you in, what page structures feel intuitive, and what you'd want to replicate.

## **Step 1: Understand Your Content**

### **Is your content ready?**

Spotlight exhibits can include:

* **Items from your repository** — digitized objects with metadata pulled from your institution’s repository or catalog. These typically support search, browse, and facets.  
* **Manually added items (from your computer or the web)** — digitized objects with metadata that you upload or link to directly in Spotlight. These may support search and browse, depending on how your exhibit is configured.  
* **Manually uploaded images and files** — images you upload directly to exhibit pages. Useful for supplementary visuals, but not searchable as items.  
* **Narrative text** — written context, interpretation, and storytelling you add directly to pages.

### **Do a quick readiness check**

Before you start building, confirm:

* Items you want to include are digitized, accessible, and described with metadata (if using item-level search)  
* You've reviewed rights and access permissions for all items and images you plan to use  
* You have images available for page layouts, a masthead, and browse category thumbnails (if you will be creating browse categories)  
* You've drafted or at least outlined the narrative text you'll write

## **Step 2: Plan Your Exhibit Structure**

A Spotlight exhibit has a few standard building blocks. Getting familiar with them before you start will help you plan your page structure.

### **Page types**

**Home page** — Your exhibit's front door. A combination of text and compelling images works best. This doesn't need to be long; a clear title, a compelling image or widget, and a brief invitation to explore is often enough. 

**Browse page** — Curated groupings of items that help users explore your content by topic, theme, or category. These are created as Browse Categories (based on search terms, metadata values, or tags) which can optionally be organized into Browse Groups to structure larger or more complex collections.

**Feature pages** — Flexible narrative pages where you tell the story of your exhibit. You can mix text, images, item displays, and media. Use these to introduce themes, provide historical context, or highlight selected objects.

**About pages** — Background on the collection or exhibit content, acknowledgments for contributors, and contact information. Every exhibit should have at least one About page with a contact listed.

### **Draft your outline**

Before building anything, sketch out:

1. Your exhibit title and a short description  
2. The main themes or sections (these become Feature pages or Browse categories)  
3. Which items belong to which themes  
4. What the narrative arc of the exhibit is — what order should a visitor move through the pages or content?

A simple document or whiteboard sketch is fine. The goal is to have a map before you start building.

## **Step 3: Set Up Your Exhibit**

Once you have access to your exhibit dashboard, your first tasks are configuration steps that affect the whole site.

### **Basic settings**

* **Title and subtitle** — Clear and descriptive  
* **Short description** — This appears on your institution's exhibits landing page. Keep it concise; test that it displays fully when visitors hover over your exhibit tile.  
* **Masthead image** — A compelling image that represents your exhibit. Make sure to enable "show background image in masthead" in your settings.  
* **Contact email** — Include a contact email for the person who should receive feedback about the exhibit.

### **Add Items**

If you’d like to enable item-level searching in your exhibit you will need to add items in one of two ways:

* **From your repository**: Items are harvested into Spotlight from your digital repository and catalog. Work with your service team to manage this process.  
* **Manually uploaded items**: For images not in your repository, you can upload items directly from your computer or link to them on the web and add metadata manually.

### **Metadata and search configuration**

If your exhibit includes items with metadata:

* **Turn off unnecessary metadata fields** — In an exhibit context, you rarely need to display every metadata field. Leave only the top most informative fields visible in List view (e.g. Creator, Date, Location); consider hiding others.  
* **Turn off unnecessary search facets** — Simplify the interface by hiding facets that aren't useful for your specific collection.  
* **Turn off less useful result page types** — List and Gallery views work well for most exhibits. Enable Masonry or Slideshow views if your exhibit is highly visual.

## **Step 4: Build Your Pages**

### **Start with the home page**

Keep it simple and visual. Good home pages typically include:

* A short welcoming text block (one or two sentences)  
* An eye-catching widget featuring images from the exhibit (item grid, browse category, and pages widgets all work well)  
* Optional: a search bar or facets, if your exhibit is search-driven

### **Add Browse categories**

If using item-level search, create Browse categories to help visitors explore your collection. For each category:

* Give it a clear, meaningful label  
* Add a thumbnail using a relevant image from your exhibit  
* Consider adding a description or enabling "search within" on each category for deeper exploration  
* Consider adding Browse groups to help visitors if you have a large number of Browse categories that can logically be grouped together.

### **Build Feature pages**

Write and add your narrative content. A few guidelines as you build:

* **Use proper heading hierarchy.** The page title is always H1. Use H2 for major sections, H3 for subsections. Don't skip levels. Break long pages into sections with clear headings to improve readability and navigation.  
* **Write descriptive link text.** "Browse the photograph collection" rather than "click here" or exposed URLs.  
* **Keep bold and italics minimal.** Use headings and plain language to convey structure and emphasis instead.  
* **Add alternative text to images.** Describe what's in the image meaningfully, not just its filename. Page context is key in writing good alternative text.

### **Build the About page**

At a minimum, include:

* A contact with job title and email  
* Acknowledgment of everyone who contributed — including digitization staff, metadata staff, students, and hourlies who often receive no public credit  
* Consider including a page on how to access the physical materials

Additional About pages are optional, but can be helpful to provide credit to funders, explain how the exhibit was curated, include a bibliography, and more.

## **Step 5: Review Before You Publish**

Before you publish, check your exhibit against this list:

### **Content review**

- [ ] Exhibit title and description are clear and complete  
- [ ] Home page is visually engaging  
- [ ] All Feature pages have accurate, proofread text  
- [ ] Browse categories have meaningful labels and relevant thumbnail images  
- [ ] About page includes at least one contact and acknowledgments

### **Accessibility review**

- [ ] Heading hierarchy is correct on all pages (no skipped levels)  
- [ ] All images have meaningful alternative text  
- [ ] Link text is descriptive (no "click here" or exposed URLs)  
- [ ] Bold and italics are used sparingly and not as substitutes for headings  
- [ ] Any embedded files (PDFs, video, audio) are accessible  
- [ ] Exhibit description displays fully on the exhibits landing page

### **Configuration review**

- [ ] Unnecessary metadata fields are turned off  
- [ ] Unnecessary search facets are turned off  
- [ ] Browse categories and About pages are published (so they appear in the navigation)  
- [ ] Masthead image is enabled in settings  
- [ ] Contact email is set and reaches an active inbox

> **Tip:** You can preview your exhibit exactly as it will appear to visitors at any time during building — you don't need to publish it to see how it looks.

## **Step 6: Request a Review and Publish**

Many institutions require a pre-publication review before an exhibit goes live. Contact your local Spotlight administrator or service team to request one. Allow at least a week for the review, and be prepared to address any issues identified.

Once your exhibit passes review, you are ready to go live.

## **Step 7: Spread the Word**

Publishing is just the beginning. A few things to do once your exhibit is live:

* **Announce it.** Write a blog post, news item, or email announcement. Include a brief description of the exhibit, a link, and credit to anyone who contributed.  
* **Share through relevant channels.** Departmental newsletters, topical listservs, social media, and course pages are all good starting points.  
* **Link to the exhibit's persistent URL.** Use whatever stable, persistent link your institution assigns.  
* **Notify any cataloging or discovery services** at your institution so the exhibit can be indexed and made findable.

## **Step 8: Plan for Maintenance**

Exhibits don't maintain themselves. Build a habit of:

* Checking for broken links periodically  
* Reviewing content for accuracy as collections evolve  
* Updating items or adding new content when the collection grows  
* Coordinating with your Spotlight administrator when you need to add or change curators, or if the exhibit needs to be retired

Document your decisions and the exhibit's structure somewhere outside the platform — this helps whoever stewards the exhibit in the future.