Here's one way of creating and registering your own renderer.

1. Create a folder in app/navigation_renderers
2. Put your renderer in there - my_list.rb
3. Add it to the load path in config/application.rb (for Rails3)
4. Tell SimpleNavigation about your renderer in an initializer file, like config/initializers/simple_navigation.rb:

```
SimpleNavigation.register_renderer :my_list => MyList
```