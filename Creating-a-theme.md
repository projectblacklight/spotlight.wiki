## Add your theme to Spotlight

1. Name your theme (eg nothumb).

2. Create an image of your theme called <name>_preview.png and add it to app/assets/images/spotlight/themes (nothumb_preview.png)

3. Edit application.css so that it doesn't have the call to include the tree or it will include itself in your theme's call.  You have to individually call all of the necessary files:

```css
 /*= require blacklight_gallery.css.scss
 *= require blacklight_oembed.css.scss
 *= require blacklight.scss
 *= require openseadragon.css
 *= require spotlight.scss
 */
```

4. Create your CSS file called application_<name>.css and place it in app/assets/stylesheets

5. Add a precompile call for your CSS file in config/initializers/assets.rb:

    `Rails.application.config.assets.precompile += %w( application_nothumb.css )`

6. Add your theme name to config/initializers/spotlight_initializer.rb:

    `Spotlight::Engine.config.exhibit_themes = %w[nothumb default]`
