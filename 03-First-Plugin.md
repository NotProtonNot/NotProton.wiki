# 2. Getting started

The smallest type of plugin is a switch in Steam that sets one environment variable for one game. There are titles that need giant blocks of text pasted into the Launch Options box in order to function. A very tiny plugin can do that instead. This gives me an opportunity to go over the syntax of a plugin.

Plugins live here:

    ~/Library/Application Support/notproton/plugins/

In the future, I will add support for storing a plugin in a sub-folder of the plugins directory.

Here is a plugin: 

```ini
# My first plugin.
[NOTPROTON_MYFIXBRAND_WINELOG]
label = I am a plugin
env   = WINEDEBUG=+loaddll,fixme-all
```
And that’s it, you now have an option that will appear in Properties - Compatibility that sets that value.

The name in the brackets is the row's ID. Each `[ID]` you write in a file becomes one row in Steam: a single switch, dropdown or slider. The ID has to start with `NOTPROTON_`, and after that you can only use capital letters, numbers and underscores. I recommend setting your developer name as the second part of the ID, followed by a name that describes the functionality to you.

The `label` is shown to the user inside of Steam. One row can have up to 16 `env` lines. 

Some environment variables are skipped intentionally, because NotProton sets them itself during a launch. These include anything starting with `DYLD_`, `STEAM_COMPAT_` or `NOTPROTON_`, plus `PATH`, `HOME`, `CX_ROOT`, `CX_HOME`, `WINEPREFIX`, `WINELOADER`, `WINESERVER`, `WINEDLLPATH`, `WINEDLLOVERRIDES` and a few others. In all cases, there is a better way to ‘do what you are trying to do’ than messing with those values.

These skips are logged in notproton-run.log, which sits at the root of the game’s prefix (steamapps/compatdata/<appid>/, next to pfx). The logs are your friend. There are multiple - a Wine log at ~/Library/Application Support/notproton/launchers/<appid>/notproton-wine.log, the run log at the root of the game’s prefix and the core ~/Library/Application Support/notproton/notproton.log.

Here’s a slightly more complex plugin:

```ini
[NOTPROTON_ENV_WINEDEBUG]
label       = Wine log detail
description = Extra detail in the Wine log. Some of these slow games down.
type        = choice
choice      = +loaddll,fixme-all = DLL loads
choice      = +seh,fixme-all = Exceptions
choice      = +loaddll,+seh,fixme-all = Both
```
That works exactly how you think it would.

```ini
[NOTPROTON_ENV_MY_TEST_LEVEL]
label       = Test level
description = Sets MY_TEST_LEVEL.
type        = slider
min         = 0
max         = 10
step        = 1
default     = 5
```
This gets you a slider. Sliders were introduced because someone asked for them, I believe? I barely remember. But they are here.

```ini
[NOTPROTON_ENV_EXAMPLESCOPE_HZ]
label       = Frame pacing target
type        = slider
default     = off
choice      = off = Off
choice      = 30 = 30 Hz
choice      = 60 = 60 Hz
choice      = 120 = 120 Hz
```

This type of slider only stops at the options you specify.

Of course, plugins can have multiple options.

```ini
[NOTPROTON_DEBUGGING]
label       = Debugging tools
description = Shows a couple of rows for poking at a game.

[NOTPROTON_ENV_DXVK_HUD]
label       = DXVK HUD
description = What the DXVK overlay shows
type        = choice
depends     = NOTPROTON_DEBUGGING
choice      = fps = Frame rate
choice      = full = Everything
choice      = devinfo,fps = GPU and frame rate

[NOTPROTON_ENV_MY_DEBUG_LEVEL]
label       = Test level
type        = slider
depends     = NOTPROTON_DEBUGGING
min         = 0
max         = 10
step        = 1
default     = 5
```

`depends` hides a row until another row is switched on. In this example, the DXVK HUD and test level rows stay hidden until you switch on `NOTPROTON_DEBUGGING`.

## Give your rows their own heading inside of Steam, please

If you don’t specify a `group`, your rows get thrown under a ‘Developer’ heading.

`group` gives rows their own section with their own heading. Add this to the parent row:

```ini
group       = Debugging
```

## Also assign a name for the plugin itself

```ini
[NOTPROTON_DEBUGGING]
label = Debugging tools
name  = Debugging Tools
group = Debugging
```

`name` is not shown inside of Steam. It is for the NotProton app's Plugins screen, which lists one entry per .conf file. The entry's title is the `name` of the first row in the file.

## Specify a plugin as being intended for a specific game

`apps` is where you can specify a Steam AppID. Give a row one or more (one per line, up to 16) and the row only shows on those games’ pages (unless the user enables the override for this in Steam Settings - Compatibility):

```ini
apps = 1245620
apps = 4084710	
```

## Specify intended graphics backend

```ini
[NOTPROTON_ENV_D3DM_MAX_FPS]
label             = Frame rate cap
type              = choice
graphics_backends = d3dmetal auto
default           = 0
choice            = 0 = No limit
choice            = 70 = 60 fps
choice            = 32 = 30 fps
```

Some plugins only work with a specific graphics backend. You can specify this in the configuration. This will move your plugin ‘up’ into the Graphics section of the Compatibility page and hide your plugin when an incompatible backend is selected by the user.

`auto` means that the Graphics dropdown in Compatibility is set to Automatic.

The numbers in these examples are not typos, I promise.

## Switches

When you switch a row on, NotProton adds something to the game's launch options. When you switch it off, that's normally just removed again. Most of the time this is sufficient.

Some programs treat "this setting isn't there" differently from "this setting is 0". For those, you can tell the switch what to write in each position:

```ini
[NOTPROTON_ENV_RENDERDOC_HOOK_EGL]
label   = RenderDoc: hook EGL
on      = 1
off     = 0
```

`on` is what's written when the switch is on. If you leave it out, it's `1`.
`off` is what's written when the switch is off. If you leave it out, nothing is written.

The ID starts with `NOTPROTON_ENV_`, so the game gets a variable called `RENDERDOC_HOOK_EGL`.

With this row, the game sees `RENDERDOC_HOOK_EGL=1` when the switch is on and `RENDERDOC_HOOK_EGL=0` when it's off.

This only works on a switch without `env` lines. A switch with `env` lines writes them when it's on, removes them when it's off, and ignores `on` and `off`.

## "(Not Installed)"

A row can say which files it needs with `requires`. If the required files are missing, the row is greyed out and its label gets "(Not Installed)" appended to it. 

That covers the basic syntax used in simple plugins. 
