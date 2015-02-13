#Important Stuff
##Completely Override Editor
If you want to totally override the editor you can find the editor here:
`/libs/cq/gui/components/authoring/editor` <br>
This includes the jsps for rendering the editor
* body.jsp
* head.jsp
* includeCssLibs.jsp
* includeJsLibs.jsp
<br>
One thing I want to point out is inside the include*Libs.jsp we see [<ui:includeClientLib](http://docs.adobe.com/docs/en/cq/current/javadoc/com/adobe/granite/ui/tags/IncludeClientLibraryTag.html)
this is the new way of including client libraries instead of [<cq:includeClientLib](http://docs.adobe.com/docs/en/cq/5-6/javadoc/com/day/cq/wcm/tags/IncludeClientLibraryTag.html) which is now deprecated.  I am not sure if <cq:includeClientLib will be supported in AEM 6.1. 


looking at the page information button in the geometrixx media english page

pageinfo is the node of type granite/ui/components/foundation/hyperlink this seems to just be a jsp file for an anchor tag <a>


/libs/cq/gui/components/authoring/clientlibs/editor


/libs/cq/gui/components/authoring/clientlibs/editor/js/ui/ui.globalBar.js

#Custom Page Action 
##Attempting to modify Global bar (headerbar)
1. **Copied** /libs/wcm/jcr_root/core/content/editor **node to** /apps/wcm/jcr_root/core/content/editor
* specified changed /apps/wcm/jcr_root/core/content/editor/jcr:content/content/items/content/header/items/headerbar
* copied pageinfo and pageinfopopover and changed the name to myflag and myflagpopover
* changed property icon to icon-flag
**Result:** a flag button in the Global bar
/libs/cq/gui/components/authoring/headerbar
**References:**
http://www.slideshare.net/DamienAntipa/cqgems slides 41 - 42
http://docs.adobe.com/docs/en/aem/6-0/develop/extending/customizing-page-authoring-touch.html