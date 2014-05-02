Here's one way of creating and registering your own renderer.

1. Create a folder in _app/navigation_renderers_
2. Create your renderer and put it in there (e.g. _my_custom_renderer.rb_)
3. Add it to the load path in _config/application.rb_ (Rails 3 and 4) or _config/environment.rb_ (Rails 2)
4. Tell simple-navigation about your renderer in an initializer file, like _config/initializers/simple_navigation.rb_:

``` ruby
SimpleNavigation.register_renderer my_renderer: MyCustomRenderer
```

Then you can use the renderer in the render_navigation call:

``` haml
#navigation= render_navigation renderer: :my_renderer
```

Or you can also use it without registering, just specify your class:

``` haml
#navigation= render_navigation renderer: MyCustomRenderer
```