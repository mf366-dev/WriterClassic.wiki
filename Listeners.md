# What are Listeners?
Listeners (BETA) were introduced in v11.0.0. You create one in a plugin and then when it listens to the target, it runs the output.

# Creating a Listener
Let's say we want to show a popup saying "Saved at PATH" everytime a user Saves As.

The syntax would therefore be:

```py
my_listener = Listener(bytes("my_very_own_plugin", "utf-8"), save_as_file, my_already_defined_func)
```

# Going Over the Arguments
- **id:** a unique ID for your listener. It should contain the name of your plugin and the version of it in order not to immitate and existing ID. This ID is compressed and then base64 encoded.
- **target:** this is the function you want to listen. This should be a WriterClassic function but in theory, you can use a function made by your plugin. It is out of this page's scope to explain how to do so.
- **output:** this is the function that runs when the target is detected. It can be a lambda.

# Introducing the Condition
There's another argument (`condition`) which is optional and, by default, is set to a string containing True. 

When the target is run, the output runs. However, if the condition is evaluated as False, it does not run.

The condition can access the WriterClassic globals as readonly.

With out new knowledge, let's add a condition.

Just to showcase it let's use `random`. Of course you should do an actual condition though.

```py
my_listener = Listener(bytes("my_very_own_plugin", "utf-8"), save_as_file, my_already_defined_func, "random.randint(0, 100) > 50")
```

Basically, we set so this listener only runs 50% of the times `save_as_file` gets called.

# Activating the Listener
Creating a Listener does not activate it... yet.

Here's how to do it:

TO BE ADDED
