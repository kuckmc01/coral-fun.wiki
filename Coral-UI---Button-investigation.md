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

This code makes it possible to add a property of imagePath or imageClass that will be picked up
by this piece of code.  So basically if icon is empty or blank then it will use the image, in this case the image path is the absolute path.
![slide1](https://cloud.githubusercontent.com/assets/2645263/6237242/01983674-b6bf-11e4-9c7d-8e23caaf5016.jpg)
Here is the code that picks up the image:
```java
    if (icon != null  && icon.length() > 0) {
        %><i class="coral-Icon <%= cmp.getIconClass(icon) %> coral-Icon--size<%= iconSize %>"></i> <%
    }else{
    	if( imagePath != null){
    		%><img src="<%=imagePath%>" class="<%=imageClass%>" /><%
    	}
    }
```

# Custom Edit Bar Action
There are two ways to create custom edit bar actions.  The first can be found at https://github.com/Adobe-Marketing-Cloud/aem-authoring-extension-toolbar-screenshot.  This way adds the function to <strong>all</strong> edit bars.
The second adds it only to the component.

## Edit Bar Action for all components
The folders created 
``` /authoring/ext/toolbar/android ``` (I do not know if this is required)
``` /authoring/ext/toolbar/android/js ```
android folder contains .content.xml 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<jcr:root xmlns:cq="http://www.day.com/jcr/cq/1.0" xmlns:jcr="http://www.jcp.org/jcr/1.0"
          jcr:primaryType="cq:ClientLibraryFolder"
          categories="[cq.authoring.editor.hook]"/>
```
js folder contains toolbar.android.js
The key thing to point out is: ''' author.EditorFrame.editableToolbar.registerAction('ANDROID', actionDef); ''' this is how the item is persisted.

## Edit Bar Action for only one component
For this method create a component then under the component create a cq:editConfig node then under that create cq:actionConfigs node then under that create another node the name doesn't matter.
Add properties to the last node:
* handler - javascript function for action when clicked
* icon - ie coral-Icon--gear
* text - the hover text

Looking at the image below we can see the similarities between the two approaches:
![custom ui](https://cloud.githubusercontent.com/assets/2645263/6251730/9179d62c-b763-11e4-9d46-c474f8a3794a.jpg)
<hr>
I was trying to figure out how to create the edit bar action but with only one component and dynamically.

The important players look like Toolbar.js, edit.Toolbar.js, Editable.js, edit.js, and maybe edit.action.js
<table>
<tr><th>Files</th><th>Location</th></tr>
<tr><td>edit.Toolbar.js, edit.js, edit.action.js</td><td>/libs/cq/gui/components/authoring/clientlibs/editor/js/edit</td></tr>
<tr><td>Toolbar.js</td><td>/libs/cq/gui/components/authoring/clientlibs/editor/js/ui/Toolbar.js</td></tr>
<tr><td>Editable.js</td><td>/libs/cq/gui/components/authoring/clientlibs/editor/js/model/Editable.js</td></tr>

<table>

My method for testing this was through the console in the chrome browser.
<ol>
<li>  (cq)
<pre>
var domEditable = Granite.author.ContentFrame.getDocument().find("cq[data-path='/content/geometrixx-media/en/jcr:content/grid-12-par/*']");
</pre>
</li>
<li>
<pre></pre>
</li>
<li>
<pre></pre>
</li>
</ol>

`1.` Get the editable's dom element (cq)

```javascript
var domEditable = Granite.author.ContentFrame.getDocument().find("cq[data-path='/content/geometrixx-media/en/jcr:content/grid-12-par/*']");
```
 `2.` Create the actionDefinition

```javasript
    var actionDef = {
        icon: 'coral-Icon--android',
        text: Granite.I18n.get('Android,'),
        handler: function (editable, param, target) { // will be called on click
        	$('#ContentFrame').contents().find('div.media-page-content')
        	.css('background-image','url(https://rajitha4.files.wordpress.com/2014/11/android.png)');

        },
        trueisNonMulti: true

    };
```
`3.` Convert the dom to an Editable object

```javascript 
var editable = Granite.author.edit.createEditable(myEditable); 
```

`4.` Add the button and action to the editable

```javascript 
Granite.author.EditorFrame.editableToolbar.appendButton(myEditable,'MYBUTTON',actionDef); 
```

**Result:** I see the icon in the component's edit bar but when I click it I get a path of undefined error.  So I am not sure what I'm missing.

##Multi-selection

### TO DO: Research ###

**References:**
http://www.slideshare.net/DamienAntipa/cqgems slides 41 - 42
http://docs.adobe.com/docs/en/aem/6-0/develop/extending/customizing-page-authoring-touch.html
https://github.com/Adobe-Marketing-Cloud/aem-authoring-extension-toolbar-screenshot
http://docs.adobe.com/docs/en/cq/current/developing/components.html