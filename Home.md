# Welcome to the Sitecore.Agency!

Setup:
* .Net Framework 4.6.2
* Sitecore 8.2 Update 4
  * Sitename: agency
  * Host: agency.local
  * Location: agency
* Download git repository
* Edit the following files
  * /src/Project/Habitat/code/App_Config/Include/Project/z.Habitat.DevSettings.config
  * /gulp-config.js
  * /publishsettings.targets
* npm install
* gulp
* /unicorn.aspx



Watchers:
* gulp Auto-Publish-Views
* gulp Auto-Publish-Assemblies
* gulp Auto-Publish-Css

## Component Development Workflow
### Content Editor
* Template
* Model
* Controller
* View
  * Content Manager View
  * Client View
* Rendering
  * Set datasource template
  * Set datasource location
* Add Rendering to Page Layout
* Test and refine it

### Experience Editor
* Placeholder Settings
* Custom Buttons
* Test and Refine it