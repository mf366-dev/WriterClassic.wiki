# What are Listeners?
Listeners (BETA) were introduced in v11.0.0. You create one in a plugin and then when it listens to the target, it runs the output.

# Creating a Listener
Let's say we want to show a popup saying "Saved at PATH" everytime a user Saves As.

The syntax would therefore be:

```
my_listener = Listener(bytes())
```