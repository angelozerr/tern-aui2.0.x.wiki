# Features

This section shows features of the AlloyUI 2.0.x tern plugin. Here AlloyUI 2.0.x tern plugin is executed inside Eclipse IDE with tern.java but this plugin can be used with Browser, Emcas, Vim, Sublime Text.

## YUI#use
  
Here completion for **YUI#use** : 

```javascript
YUI().us
```

![Completion for YUI use](images/CompletionForYUI_use.png)

Note that you can use **AUI** too : 

```javascript
AUI().us
```

![Completion for AUI use](images/CompletionForAUI_use.png)

## YUI Class 

Here completion for YUI Classes like [AceEditor](http://alloyui.com/versions/2.0.x/api/classes/A.AceEditor.html) :

```javascript
YUI().use("aui-ace-editor", function(Y) {
	new Y.
})
```

![Completion for YUI Class AceEditor](images/CompletionForY_AceEditor.png)

You can notice that YUI completion provides in the second popup documentation and a link to the online documentation.
 
### YUI Methods/Properties Class

[AceEditor](http://alloyui.com/versions/2.0.x/api/classes/A.AceEditor.html) extends YUI3 Widget

In the following sample : 

```javascript
YUI().use("aui-ace-editor", function(A) {
	new A.AceEditor({
	  
	}). // here Ctrl+Space shows methods/properties like render, etc
```	

You can see for instance : 

 * `getSelection` method coming from AlloyUI 2.0.x.
 * `getSkinName` method coming from YUI3.

![Completion for methods/properties of AceEditor](images/CompletionForY_AceEditorMethods.png)

### YUI Attributes Class

In the following sample : 

```javascript
YUI().use("aui-ace-editor", function(A) {
	new A.AceEditor({
	  // here Ctrl+Space shows attributes like useSoftTabs, etc
	})
```	

You can see for instance : 

 * `highlightActiveLine` property coming from AlloyUI 2.0.x.
 * `boudingBox` method coming from YUI3.
 
![Completion for attributes of AceEditor](images/CompletionForY_AceEditorAttributes.png)

### YUI use module

YUI and AlloyUI tern plugins supports now completion and validation for both **modules** (eg : `aui-tree`) and **submodules** (eg : `aui-tree-data`) : 

 * Completion for available modules : 

![Completion for use](images/CompletionForYUseModules.png)

 * Completion for available submodules : 

![YUI submodules completion](images/EclipseIDE_YUICompletionForYUseSubModules.png)

You can validate module with tern-lint : 

![Completion for use validation](images/ValidationForYUseModules.png)

## YUI Node

### Event

You can benefit with Event completion for parameter of function which are an event callback: 

![Completion for Function Event](images/CompletionForY_NodeFnEvent.png)