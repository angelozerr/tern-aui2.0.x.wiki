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

### YUI Class extension & mix

[Anim](http://yuilibrary.com/yui/docs/api/classes/Anim.html) class extends [Base](http://yuilibrary.com/yui/docs/api/classes/Base.html) which provides none methods/properties but which **uses** several classes like [BaseCore](http://yuilibrary.com/yui/docs/api/classes/BaseCore.html), [AttributeCore](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html). The tern plugin is able to mix 
BaseCore, AttributeCore methods/properties in Base to provide for instance [addAttr](http://yuilibrary.com/yui/docs/api/classes/AttributeCore.html#method_addAttr):

![AlloyUI Anim & Mix](images/EclipseIDE_AlloyUIAnimClassWithMix.png)

### YUI use module

YUI and AlloyUI tern plugins supports now completion and validation for both **modules** (eg : `aui-tree`) and **submodules** (eg : `aui-tree-data`) : 

![YUI submodules completion](images/EclipseIDE_YUICompletionForYUseSubModules.png)

You can validate module with tern-lint : 

![Completion for use validation](images/ValidationForYUseModules.png)

## YUI Node

### Event

You can benefit with Event completion for parameter of function which are an event callback: 

![Completion for Function Event](images/CompletionForY_NodeFnEvent.png)

### Augments

AlloyUI [A.Node](http://alloyui.com/api/classes/A.Node.html) augments the [YUI3 Node](http://alloyui.com/api/classes/Node.html) with more util methods. The tern plugin is able to mix YUI3 node with AlloyUI A.Node to provide for instance [ancestorsByClassName](http://alloyui.com/api/classes/A.Node.html#method_ancestorsByClassName):

![AlloyUI augments node](images/EclipseIDE_AlloyUIAugmentsNode.png)

## YUI Config

Completion for Object literal for YUI config is available.

### Instance Config

[YUI instance config](http://yuilibrary.com/yui/docs/yui/index.html#instance-config) is supported : 

![Completion for Function Event](images/EclipseIDE_YUIInstanceConfig.png)

### YUI.GlobalConfig

[YUI global config](http://yuilibrary.com/yui/docs/yui/index.html#yuiglobalconfig) is supported : 

![Completion for Function Event](images/EclipseIDE_YUIGlobalConfig.png)
