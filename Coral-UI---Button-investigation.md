looking at the page information button in the geometrixx media english page

pageinfo is the node of type granite/ui/components/foundation/hyperlink this seems to just be a jsp file for an anchor tag <a>


/libs/cq/gui/components/authoring/clientlibs/editor


/libs/cq/gui/components/authoring/clientlibs/editor/js/ui/ui.globalBar.js

#Custom Page Action 
##Attempting to modify Global bar (headerbar)
1. **Copied** /libs/wcm/jcr_root/core/content/editor **node to** /apps/wcm/jcr_root/core/content/editor
- specified changed /apps/wcm/jcr_root/core/content/editor/jcr:content/content/items/content/header/items/headerbar
- copied pageinfo and pageinfopopover and changed the name to myflag and myflagpopover
- changed property icon to icon-flag
**Result:** a flag button in the Global bar
/libs/cq/gui/components/authoring/headerbar
**References:**
http://www.slideshare.net/DamienAntipa/cqgems slides 41 - 42
http://docs.adobe.com/docs/en/aem/6-0/develop/extending/customizing-page-authoring-touch.html