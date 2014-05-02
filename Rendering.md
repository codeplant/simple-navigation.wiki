To render the configured navigation the plugin uses renderers. You can use one of the built-in renderers or you can even provide your own [[Custom Renderers]] if you like. See [[Registering Renderers]] for more details.

The main method to render your navigation in the view is __render_navigation__. To tell the plugin which renderer to use you can

* set the renderer in the _config/navigation.rb_ file, or
* specify the renderer in the __render_navigation__ call

If you don't specify a renderer explicitly the plugin uses the list renderer by default, which renders the navigation as an HTML list.

Read on to render the navigation as 

* __HTML list:__ [[Renderer::List]] (default)
* __Breadcrumbs:__ [[Renderer::Breadcrumbs]]
* __Links list:__ [[Renderer::Links]]
* __Text:__ [[Renderer::Text]]
* __JSON:__ [[Renderer::Json]]

In addition to render the navigation, you also have the option to just render the name of the currently active item.

See [[Active Navigation Item Name]] for more details.