jQuery-Mustache API Reference

## Adding Templates
There are three main ways to register Mustache templates using jQuery-Mustache.  Note that all templates are trimmed of leading and trailing whitespace via jQuery's `$.trim` method.

### $.Mustache.add(templateId, templateSrc)
The most basic way to add a template from a String value, the template id is used to identify, and retrieve the template value when you want to render it.
	
	// Register a Mustache template.
	$.Mustache.('template-id', '<p>Hello, {{name}}!</p>');
	
### $.Mustache.load(url)
Loads one or more templates from an external template file (typically an HTML document).  The template file should contain one or more `<script>` tags which include the template source.  Templates script tags must include a unique id (used as the template-id value) and the expected `domTemplateType` (defaults to `text/html`).  This method returns a jQuery deferred object which will resolve when the templates have been added and are ready for use.

	// Load all the Mustache templates contained in 'my-templates.html' file.
	$.Mustache.load('my-tempates.html').done(
		function () { 
			console.log("Templates loaded");
		});
	);
	
### $.Mustache.addFromDom
Adds one or more templates from the DOM (current page).  If you don't supply any arguments then this method will extract templates from all the `<script>` tags which have the expected `domTemplateType` (defaults to `text/html`).

	// Add all templates found in the current page.
	$.Mustache.addFromDom();

Alternatively you can specify one or more script element Ids to add if you want to be more specific:

	// Add two named templates from the current page.
	$.Mustache.addFromDom('template-one', 'template-two');
	
Note that loading templates from the DOM requires the [DOMReady](http://api.jquery.com/ready/) event to have been fired.

## Rendering Templates
Once a template has been added it can be rendered by supplying the target template id and a viewModel (the Object which contains the data to render).

### $.Mustache.render(templateId, viewModel)
Returns the rendered output of a Mustache template.  If the template has not been added, and the `warnOnMissingTemplates` is true an error will be thrown.

	// Render a Mustache template.
	var rendered = $.Mustache.render('template-id', { name: "Jonny" });

### $('#target').mustache(templateId, viewModel);
Modifies the contents of the targeted element with a rendered Mustache template.  A chained wrapper is returned so you can continue chaining jQuery calls on the target element.

	// Render a Mustache template into #container and then fade it in.
	$('#container').mustache('template-id', { name: "Jonny" }).fadeIn();

You can supply an Array of viewModels to allow you to render a collection of templates without a loop:

	// Renders the Mustache template into the #container element twice.
	var viewModels = [ { name: "Jonny" }, { name: "Cat" } ];
	$('#container').mustache('template-id', viewModels);


## Configuration and Debugging

### $.Mustache.options
The jQuery-Mustache plugin can be configured before use with the following options:

| Name | Default | Description |
|--------------------------|-----|-----------|
|`warnOnMissingTemplates`|false| If set to `true`, jQuery-Mustache will throw an Error (via jQuery's `$.error` callback) if a supplied templateId has not been added.  This feature can aid with debugging.
|`allowOverwrite`|true|If set to `true`, jQuery-Mustache will throw an Error (via jQuery's `$.error` callback)  if you try to add a templateId which has already been added.  When set to false, the new value will overwrite the previous one.|
|`domTemplateType`|text/html|Used to determine which `<script>` tags contain mustache templates when loaded from the DOM or an external template file based on their `type` attribute, eg: `<script type="text/html">`|
|`externalTemplateDataType`|text| Specifies the `dataType` attribute used by `jQuery.ajax()` when external templates are loaded.  This can be useful when working on some platforms.

To configure an option just modify it's value:
	
	// Templates will only be loaded if they are within a <script type="text/template"> tag.
	$.Mustache.options.domTemplateType = 'text/template';

### $.Mustache.templates()
Returns an Array of all template Ids which have been added.

### $.Mustache.remove(templateId);
Removes a Mustache template which has previously been added.  The Mustache tempalte will be returned.	
	
### $.Mustache.clear()
Clears all loaded templates.