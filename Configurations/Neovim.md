# Neovim

Here you will find documentation about my Neovim configuration (Lua).

## Files and folders

- [`.config/nvim`](https://github.com/Curs3W4ll/Dotfiles/tree/main/private_dot_config/nvim)

## Dependencies

My Neovim configuration requires some tools and commands to be installed.  
Some of these tools need to be in a specific version or configured specifically, so here is a resumé:

<details>
<summary>NodeJS</summary>

[NodeJS](https://nodejs.org/en) must be installed on your machine.

#### Used by

- [Mason](https://github.com/williamboman/mason.nvim) to install LSPs, DAPs, linters and formatters.

#### Check installation

```sh
node -v
```

---
</details>

<details>
<summary>Deno</summary>

[Deno](https://deno.com/runtime) must be installed on your machine.

#### Used by

- [Peek](https://github.com/toppair/peek.nvim) to preview Markdown files.

#### Check installation

```sh
deno --version
```

---
</details>

## Mason tools

Some of the [Mason](https://github.com/williamboman/mason.nvim) tools need to be configured specifically, so here is a description for each tool.

### LSPs

### DAPs

### Linters

<details>
<summary>Vale</summary>

### Installation

`Vale` is not compatible with node > v16 so make sure Neovim uses a node version <= v16.  
Use the following command to see which version of node Neovim is using.

```
:checkhealth mason
```
`mason.nvim [Languages]` > `node`.

Use [n](https://www.npmjs.com/package/n) to easily switch between nodeJS versions.

### Configuration

`Vale` needs to be configured to work.  
[Here](https://vale.sh/docs/topics/config/) are some details about possible configurations.

You can find an example configuration below.
```ini
; Use suggestions, warnings and errors
MinAlertLevel = suggestion

[formats]
; Treat mdx files as Markdown files
mdx = md

[*]
; Ignore code blocks language specification
BlockIgnores = (?s) ^(```\w+)
```

</details>

### Formatters

## Configuration organization

First of all, the main file of the configuration that links all together is the [`init.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/init.lua) file.  
This file will import every part of the configuration, which is itself split into 5 main parts:
- [`lua/commands.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/lua/commands.lua): This file contains auto-commands and user-defined Neovim commands. Mainly used to automatically change a bit the configuration according to the opened file type.
- [`lua/options.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/lua/commands.lua): This file contains Neovim options configuration. It contains the configuration of default (onboarded) Neovim built-ins.
- [`lua/keybindings/init.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/lua/commands.lua): This file contains definitions of custom keybindings. Either for interacting with Neovim itself or with external plugins. Coupled with files inside the `lua/keybindings/` directory to split keybindings categories (mainly per plugin).
- [`lua/utils.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/lua/commands.lua): This file (more acting like a Lua module) contains utility functions used while setting up the configuration.
- [`lua/plugins.lua`](https://github.com/Curs3W4ll/Dotfiles/blob/main/private_dot_config/nvim/lua/commands.lua): This file is the main skeleton of the advanced configuration. It will list and define which external plugins will be used in the configuration. It uses [Lazy](https://github.com/folke/lazy.nvim) as a plugin manager. Plugins configurations (define how each plugin will act) are in the `lua/plugins/` directory. Each plugin has its own file, named like the plugin.

### How files are linked

Every single file of the configuration is written using [Lua](https://www.lua.org/).  
To link files between us, Lua uses modules.

A module is defined as follows:
- Either by a file, for example, `mymodule.lua`
- Or by a directory containing an `init.lua` file, for example, `mymodule/init.lua`

To import a module's contents, Lua uses the `require` function (built-in).  
Following the previous example, if I do:
```lua
main.lua
---------------------------------
local mymodule = require('mymodule')
```
It will import the returned element, for example:
```lua
mymodule.lua
---------------------------------
return function displayHello()
    print("Hello world!")
end
```
That I could use like in the following:
```lua
main.lua
---------------------------------
local mymodule = require('mymodule')
mymodule() -- Here
```
If you want to do complex object returns, you should use tables, for example, if you want to be more descriptive while calling this function, you could do the following instead:
```lua
mymodule.lua
---------------------------------
local M = {}

function M.displayHello()
    print("Hello world!")
end

return M
```
```lua
main.lua
---------------------------------
local mymodule = require('mymodule')
mymodule.displayHello() -- Here
```
You can also define multiple functions or variables
```lua
mymodule.lua
---------------------------------
local M = {}

function M.displayHello()
    print("Hello world!")
end

function M.displayList(l)
    s = ""
    first = true
    for _,v in ipairs(l) do
        if not first then
            s = s .. ", "
        end
        first = false
        s = s .. v
    end
    print(s)
end

M.dumbList = { 1, 2, 3, 4 }

return M
```
```lua
main.lua
---------------------------------
local mymodule = require('mymodule')
mymodule.displayHello() -- Here: 'Hello world!'
mymodule.displayList(mymodule.dumbList) -- Here: '1, 2, 3, 4'
```

---

Their is also the `lua/tmp.lua` file.  
This file is here to fix temporary bugs that do not have a real fix for now.
