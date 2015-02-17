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
Clientslibs location:
/libs/cq/gui/components/authoring/clientlibs/editor
##Override just the headerbar
/libs/cq/gui/components/authoring/headerbar
/libs/cq/gui/components/authoring/clientlibs/editor/js/ui/ui.globalBar.js

# Custom Page Action 
## Attempting to modify Global bar (headerbar)
### Creating new link/button
1. **Copied** `/libs/wcm/jcr_root/core/content/editor` **node to** `/apps/wcm/jcr_root/core/content/editor`
* specifically changed `/apps/wcm/jcr_root/core/content/editor/jcr:content/content/items/content/header/items/headerbar`
* copied pageinfo and pageinfopopover and changed the name to myflag and myflagpopover
* changed property icon to icon-flag

**Result:** a flag link/button in the Global bar


### Adding image icon to link instead of ootb icons
Icon is from http://www.iconarchive.com/artist/artua.html

1. **Copied** `/libs/granite/ui/components/foundation/hyperlink/hyperlink.jsp` **file to** `/apps/granite/ui/components/foundation/hyperlink/hyperlink.jsp`
2. Added a way for images to be picked up.  By default adding icons is the only option, there icons are from a list of optional icons.  The css class names are located at /etc/clientlibs/granite/coralui2/css/coral.css
Here is some more icons not sure if they are used: /libs/granite/ui/clientlibs/legacy/bootstrap/source/img/glyphicons-halflings.png
3.  Added the following two lines:

```java
String imagePath = cfg.get("imagePath",String.class);
String imageClass = cfg.get("imageClass",cfg.get("id","link")+"-image-icon");
```

this code makes is possible to add a property of imagePath or imageClass that will be picked up
by this piece of code.  So basically if icon is empty or blank then it will use the image, in this case the image path is the absolute path.

`    if (icon != null  && icon.length() > 0) {`
        `%><i class="coral-Icon <%= cmp.getIconClass(icon) %> coral-Icon--size<%= iconSize %>"></i> <%`
    `}else{`
    	`if( imagePath != null){`
    		`%><img src="<%=imagePath%>" class="<%=imageClass%>" /><%`
    	`}`
    `}`


**References:**
http://www.slideshare.net/DamienAntipa/cqgems slides 41 - 42
http://docs.adobe.com/docs/en/aem/6-0/develop/extending/customizing-page-authoring-touch.html