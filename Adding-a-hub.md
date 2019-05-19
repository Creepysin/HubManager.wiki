# Adding a hub

To add a hub do the following:

- Head into your `plugins/HubManager` folder then open the `config.yml` file
- Once inside this file were it says `commands:` add a command to the list such as `creative`

It should look like this:
```yaml
commands:
- creative
```

Once you have done that save it and restart your server.

## Setting the hub's location

To set the hub's location you need to: 

- Go to the location were you want to set the hub and stand still
- Once there do `/sethub [HUB NAME]`, so for example the creative one would be `/sethub creative`

## Setting the hub's message

To set the hub's message do:

- Head back into the plugin's `config.yml` file
- Locate were you hub's settings and change the `message:` part.

So for the creative part you would look for were it says:

```yaml
creative:
  message: §6You have been teleported to §c%name%§6!%line%You can change this message in the config.
  world: world
  x: 0
  y: 0
  z: 0
```

And modify the `message` part to whatever.

If you don't want a message then set it to ''
