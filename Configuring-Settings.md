<img align="right" width="169" alt="Configuration main menu options" src="https://cloud.githubusercontent.com/assets/111218/11411971/a0c246aa-938b-11e5-8747-656b779b8016.png">

The Configuration section of your exhibit consists of several pages where you manage the most important aspects of the exhibit site, including the exhibit title, subtitle, appearance, and the team of users authorized to help build it. **To configure settings for an exhibit, you must be logged in as a user with admin privileges for that exhibit.**

- [General](#general)
- [Appearance](#appearance)
- [Users](#users)
- [Metadata](#metadata)
- [Search](#search)

## General

The General Settings page is divided into several tabs.

### Basic settings

The "Basic settings" tab enables you to describe the most fundamental aspects of your exhibit:

<dl>
  <dt>Title</dt>
  <dd>Every exhibit must have a title. The title is displayed as a large heading in the exhibit site masthead.</dd>

  <dt>Subtitle (Optional)</dt>
  <dd>The subtitle is displayed directly beneath the exhibit title. A subtitle is optional, however creating a subtitle creates more screen real estate for your masthead.</dd> 

  <dt>Description (Optional: depends upon institutional policy)</dt>
  <dd>A short description of the exhibit. The description is not displayed within the exhibit itself, but is used for the exhibit card on the exhibits landing page. Adjust the length of the exhibit description so that all text is displayed when mousing over the exhibit card for accessibility compliance.</dd>

  <dt>Contact emails (Optional: depends upon institutional policy)</dt>
  <dd><p>When your exhibit stub is created, a link labeled "Feedback" is displayed in the very top right of your exhibit. This link displays a form by which users can ask questions or send feedback about the exhibit. Each contact you add will be sent a one-time confirmation email; after confirmation, each contact will receive a copy of any feedback sent by an exhibit user via the Feedback form. Please note a copy of any feedback is sent to each contact on a per exhibit basis only.</p>

  <p>To add additional contacts, click the plus icon in an existing contact entry.</p>
  </dd>

  <dt>Published</dt>
  <dd>An exhibit is not accessible to end-users until it is published. Exhibit admins and curators, however, can view and edit an unpublished exhibit. Exhibit viewers can view an unpublished exhibit but not edit it. A common scenario, therefore, is for an exhibit administrator to leave the Published checkbox unchecked until the exhibit has been configured and built out to a state where it is ready to viewed by the public.</dd>
</dl>

### Languages
The Languages tab is used to make your exhibit multilingual. When you make your exhibit multilingual, exhibit visitors can use a locale menu in the top bar of the exhibit website to select an alternative language with which to view your exhibit. There are two steps to making your exhibit multilingual: first, choosing a language to add to your exhibit, and second, providing translations of your exhibit UI labels and content in that language. Please note that once you have translations of UI labels for a supported language, those translations can be re-used throughout your Spotlight instance for that language.

To add an available language to your exhibit, select the language from the Language menu and then select Add language. The selected language is added to the list of languages in the Current Languages section of the page. By default, added languages are not available to exhibit visitors. They are, however, available for translations to be provided by exhibit administrators and curators on the Curation > Translations page. When an exhibit administrator decides the exhibit has been sufficiently translated to a given language, the administrator can select the Public checkbox for that language. The language is then available in the locale menu so visitors of the exhibit can view the exhibit in that language.

For more information about general strategy and considerations for making your exhibit multilingual, see this [Multilingual Exhibits page](https://exhibits.stanford.edu/exhibits-documentation/about/multilingual-exhibits).

### Import data

This tab enables you to specify an exhibit JSON file (produced via a Spotlight exhibit's **Export data** action) to use as source data for the current exhibit. This action will import any data that was previously exported from an exhibit.

You could use this action, for example, to initially populate a fresh exhibit that is based on the configuration settings of an existing exhibit and then add new content to the fresh exhibit. If you have used **Export data** to save backups or snapshots of an exhibit, you could also use this action to restore that exhibit to a previous state.

### Export data

The "Export data" tab enables you to save your current exhibit data as a JSON file. This human-readable file can be used as a backup of the exhibit data or as the starting point of a new exhibit (e.g., used as the source file in the **Import data** action).

Your site's export configurations determine what is included in the export. Export configuration options include:
1. Attachments, i.e. non-item uploaded files
2. Metadata/search configurations, including custom fields and any Blacklight configurations
3. General configurations, including title, subtitle, description, contact emails, languages, main menu customizations, and translations
4. Pages, including about pages, feature pages, the home page, browse/saved searches, and browse groups
5. Item data, including any files uploaded as items, related Solr document metadata, and assigned tags

By default, all export configurations options are enabled by default except for the item data. Custom export configurations must be added by a developer to `config/initializers/spotlight_initializer.rb`.

When item data and/or attachments are exported, the JSON file will include binary data for those files. However, this data will not always sync properly when uploaded to a new exhibit. If item data is included, this export should not be imported into a new exhibit, as this data is exhibit-specific and not portable. If attachment data is included, this export may be imported into a new exhibit, but proceed with caution and maintain backup copies of the original attachments.

### Delete exhibit

The **Delete this exhibit** action in this tab removes the entire exhibit. Before deleting an exhibit, be sure to export the exhibit data if there is any chance you might need the exhibit data in the future.

## Appearance

The Appearance settings enable you to define the general look of your exhibit.

### Site masthead

An image-based site masthead can strengthen the visual identity of your exhibit and help distinguish it from other exhibits. To add an image that will be used as a background image in the exhibit site masthead:

1. Select an option in the "Image source" section to either upload an image or select an image from the exhibit. The image will be displayed in the "Cropped image" section (depending on the size of the image, it might take a few moments for it to be displayed).
2. A rectangular cropping box is displayed over the image. You can move and adjust the size of the cropping box to select a slice of the image to use as the masthead's background image. The proportions of the cropping box are fixed so as you adjust one side of the box, the size of the other side will also change.
3. Check **Show background image in masthead**.
4. Click **Save changes** to save the cropped image and display it as the background image of the site masthead.

You can replace the site masthead image at any time by repeating the steps above. You can choose not to show a background image in the site masthead by unchecking **Show background image in masthead**.

### Site thumbnail

The site thumbnail is used to feature your exhibit on the exhibits landing page. It is also used as a preview of your exhibit on social media associated with your exhibit website, such as when a social media post that includes your exhibit URL is either expanded in the timeline or viewed on the social media post's individual permalink page.

To create a site thumbnail:

1. Select an option in the "Image source" section to either upload an image or select an image from the exhibit. The image will be displayed in the "Cropped image" section (depending on the size of the image, it might take a few moments for it to be displayed).
2. A rectangular cropping box is displayed over the image. You can move and adjust the size of the cropping box to select a slice of the image to use as the masthead's background image. The proportions of the cropping box are fixed so as you adjust one side of the box, the size of the other side will also change.
4. Click **Save changes** to save the cropped thumbnail image.

You can replace the site thumbnail image at any time by repeating the steps above.


### Main menu

The main menu of your exhibit always displays a Home link. There are three other potential menu items that, by default, will be displayed in the main menu:

- **Curated Features** - displayed when at least one feature page is published
- **Browse** - displayed when at least one browse category is published
- **About** - displayed when at least one about page is published

You can choose to not display any of these menu items, even when that item would otherwise be displayed, by unchecking the checkbox next to its label.

You can change the text used for the menu item label by clicking its label and entering a new value. For example, you could relabel "Curated Features" to "Themes" by editing its label. (Note that for the "Curated Features" menu item, the menu item label is used only when at least two feature pages have been published; if only a single feature page has been published, the title of that page is used for the menu item label.)

The Home link is always the first item in the main menu. However, you can change the order of the other menu items by dragging and dropping them in your desired order.

Click **Save changes** to save changes you make to the menu item labels, display order, or visibility status.

## Users

Spotlight exhibits can be built by a team of curators. The "Users" page enables you to add additional users that can manage and/or help curate the exhibit.

1. Select **Add a new user**.
2. Enter the username of the person you want to add. This is most likely the person's email address but depends on how Spotlight is implemented at your institution.
3. Select a role for the new user. If you assign the role of "Admin" to the user, that user will be able to perform any configuration or curatorial action on the site, including creating other users. If you assign the role of "Curator" to the new user, that user will be able to modify the settings on all of the Curation pages and be able to add and edit exhibit content, but won't have access to any of the Configuration settings. If you assign the role of "Viewer" to the new user, that user will be able to view the exhibit in its unpublished state, but they won't be able to make any changes.
4. Click **Save changes**. The new user will now be authorized to sign in to your exhibit.

A user with the role of "Admin" can edit an existing user to update that user's role or to remove that user from the exhibit team. To edit an existing user, click the pencil icon under "Actions."

## Metadata

As an exhibit site administrator, you can control which metadata fields are displayed on several types of exhibit pages and you can create additional metadata fields to supplement those that are associated with the items ingested into your exhibit.

### Display and order metadata fields

This section of the **Metadata** page shows the set of metadata fields that are associated with the items ingested into your exhibit. Also shown are columns for the Item Details page and each type of search result page available in your exhibit. To hide a metadata field from one of the listed pages, deselect the appropriate checkbox. You can also click a metadata field name to change its display label and drag and drop fields to specify the order in which they are displayed.

### Exhibit-specific fields

You can create additional, exhibit-specific metadata fields to be associated with the items in your exhibit. These exhibit-specific fields can be populated by the exhibit curators by editing the Item Details page for an item. After an exhibit-specific field is created, it can be managed (e.g., displayed or hidden on pages as described above, its display label changed) in the same way as other metadata fields.

To create an exhibit-specific metadata field, click **Add new field.** On the Add Exhibit-Specific Field page, enter a label for the new field. You can optionally add a short description of the field, which is displayed next to the field on the Item Details page in edit mode to help curators understand the purpose of the field. By default, new exhibit-specific fields are free text fields, but you can change the **Type** to "Controlled vocabulary" to enable curators to see a dropdown menu of previous values entered for this field when editing a item record.

## Search

The Search settings determine how several search-related controls are presented to end-users.

### Options

The **Display search box** option enables you to control whether your exhibit uses the default behavior of displaying a search box in the exhibit site menu bar.

You might choose to turn off the **Display search box** option if your exhibit has very few items (i.e., search is of limited utility to your users) or if you want to offer a simpler or more directed exhibit experience to your users.

If you choose to turn off the **Display search box** option you can still include browse categories (named saved searches) in your exhibit, but if you want to save a search that is constructed using search terms, you will need to turn the **Display search box** option on temporarily so that you can access the search box to perform searches that you can then save to create new browse categories.

#### Field-based search

If your exhibit site displays a search box, you can give end-users the additional option of restricting a free-text search request to a specific metadata field. By default, all metadata fields are included when a user submits a search request. If you check one or more metadata fields in the **Field-based search** section, those fields will be add to a dropdown menu in the search box. When a user selects one of these fields when submitting a search request, only records with matches in the selected field will be included in the search results.

### Facets

By default, a sidebar containing search facets is displayed on the homepage and search result pages of your exhibit website. The Facets tab enables you to control which facets to display in the sidebar, the order in which they are shown, and the labels that are used for each. Uncheck a facet to hide it from the sidebar, click a facet field name to edit its display label, and drag and drop facets to change their order in the sidebar.

You can choose whether to have your facets sorted by Frequency (most frequently used value at the top of the list and least frequently used value at the bottom of the list) or Value (alphabetical, numerical, or date order). To the far right of each facet, you'll see the word Options and an arrow. Click on either of these to expand the facet information and choose whether you'd like that facet sorted by Frequency or Value. Don't forget to scroll to the bottom of the page and click Save changes.

To hide the facet sidebar from the homepage, edit the homepage, select the Options tab, and uncheck the **Show sidebar** option. Click **Save changes** to save the update and leave edit mode.

### Results

Search result pages are displayed in response to a search performed by the user or when the user selects a browse category. The Results tab enables you to control several aspects of the search results pages. 

By default, all result page types (different page layouts of the result items) are available to the user. However, you can hide one or more page types by deselecting the **Result page types** checkbox associated with a page type. You might, for example, want to hide all result page types except "Gallery" to emphasize the visual aspect of your exhibit. 

By default, 12 items are displayed on each page of the search results. To show more items per page by default (the user can always select a different option from the results page), choose one of the other **Default per page** options.

#### Sort fields

The Sort fields section of the Results tab shows a list of metadata fields that are available to end-users for sorting search result items. You can uncheck fields to hide them from the sort dropdown menu, click a field title to change its display label, and drag and drop fields to change their order in the menu.