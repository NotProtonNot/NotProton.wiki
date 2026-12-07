## Overview

This documentation is intended for humans. It is intended to provide an overview of the plugin system without making any assumptions about the skill level of the developer. 

The NotProton plugin system is complex. This is mostly on account of the system not being one system. There are multiple different components that enable a developer to make very different things.

A plugin can be a set of patches that are applied against a Wine component, to make a game function. It could be a build of DXMT that is not included with CrossOver. It could be a DLL that is loaded into a specific game. And that barely scratches the surface.

This documentation is early, like the plugin system itself. Together, we will explore a bunch of different types of plugins, how they work, the syntax used, explanations for some design decisions made with the plugin system until I am too tired to continue writing. So, with that out of the way…

The different types of supported plugins have little in common, as they were built by different people looking to solve different problems. What they do have in common is a file format and a location that they are read from. Most plugins also have a common user-facing ‘location’ in Steam - the Game Properties -> Compatibility page.

Things plugins can do, types of plugins you can make:

- Set an environment variable for a game and present a switch for a user to control the value. 

- Load your own macOS library into the game session. 

- Change a few bytes in a Wine DLL/a game’s binary/a macOS library without modifying the actual file. This is useful for game-specific compatibility fixes. Traditionally, those fixes involve patching CrossOver files on disk and/or patching game files.

- Inject a DLL into a game without modifying the game’s files on disk. This is also useful for game-specific compatibility fixes and is preferable to writing files to the game’s folder to achieve the same result.

- Provide a graphics translation layer. You can provide a version of DXMT/DXVK or something entirely new. This type of plugin is shown under the drop down ‘Graphics’ menu on the Compatibility page.

Some games need their Steam launch arguments altered in order to function. Think ‘an EA title that needs to be launched directly through a third party mod manager so as to not attempt to load EA Javelin anti-cheat’. A plugin can add entries to the Steam ‘Launch Option’ drop down. 

The plugin system is reasonably flexible. You can do a lot with it. Let's begin.