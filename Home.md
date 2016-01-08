Welcome to the LuaBlocks wiki!

## Basic usage

To make a lua plugin, first start up the server with LuaBlocks installed.  This will initialize the plugins directory.  After doing so, open up `<server directory>/plugins/LuaBlocks/plugins`. In that directory, create a file called `myplugin.lua` in that directory.

In your plugin lua file, type the following:

```lua
require 'io.github.zacklukem.bukkit.bukkit'

myplugin = {}

-- This function is called when the plugin is enabled.
-- Here you put your basic startup code
function myplugin.onEnable ()
    bukkit.logger.info("My Plugin onEnable")
end

-- This is called when the plugin is disabled.
-- Here you put your basic shutdown code
function myplugin.onDisable()
    bukkit.logger.info("My Plugin onDisable")
end
```

## Commands
Commands are simple to use. Just create a function called myplugin.onCommand and register a command

```lua
require 'io.github.zacklukem.bukkit.bukkit'
-- To use commands, this must be imported
require 'io.github.zacklukem.bukkit.command'

myplugin = {}

function myplugin.onEnable ()
    bukkit.logger.info("My Plugin onEnable")
    -- You must register the command to make your oncommand function execute.
    command.registerCommand("myplugin", "mycommand")
end

function myplugin.onDisable ()
    bukkit.logger.info("My Plugin onDisable")
end

function myplugin.onCommand (sender, label, args)
    if label == "mycommand" then
        -- args start at index 1, not index 0
        sender.sendMessage("Hello, " .. args[1])
        return true
    end
    return false
end
```