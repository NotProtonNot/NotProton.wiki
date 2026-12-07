With the baby plugins out of the way, let’s get to the fun stuff.

A Windows game running under Crossover is, from macOS's point of view, just another macOS process. It has libraries from Apple and CodeWeavers loaded and will happily load one more library if you ask it nicely. If you have macOS code that was born to be inside that process, I have a solution for that.

Some things you can do with this: draw a HUD over a game, hook Metal calls to measure them or change them (perhaps to work around a bug), capture frames, or replace a library that CrossOver ships with, such as MoltenVK - though the variant feature is a better fit for that.

This is the wrong approach if:
- You only need to change a few bytes of existing code. That’s a patch - refer to the documentation on Patches.
- Your code needs to call Windows APIs from inside of the game. Refer to ‘Loading a Windows DLL’ for how to solve that problem.
- You are providing a replacement for an entire Wine component. That is a variant. Refer to the variant documentation.

Here’s a config:

## Yummy Dylib

```ini
inject   = 1
requires = path/to/your.dylib
```

`requires` specifies your file. `inject = 1` means "load it into the game".

You can give up to four `requires` lines. They are alternatives and not additional components to load. They are tried in order and the first one that exists is the one that gets loaded. This can be handy for "my development build if it's there, otherwise this one followed by that one”. Obviously this is a pretty bad practice and not one I recommend for consistent behavior. Anyway…

## Some example code

Here’s a library that does nothing except announce that it was born. hello.c

```c
#include <stdio.h>
#include <unistd.h>

__attribute__((constructor))
static void hello_init(void) {
    fprintf(stderr, "hello: loaded into pid %d\n", (int)getpid());
}
```

Build it for both architectures and put it somewhere stable:
```sh
mkdir -p ~/.local/share/np-hello
clang -arch x86_64 -arch arm64 -dynamiclib -o ~/.local/share/np-hello/hello.dylib hello.c
```

Plus the plugin config, make `~/Library/Application Support/notproton/plugins/60-hello.conf`:

```ini
[NOTPROTON_HELLO]
label       = Hello library
description = Loads hello.dylib into the game, it says hello
inject      = 1
requires    = .local/share/np-hello/hello.dylib
```

**Check the Compatibility Panel** and you should see a switch called "Hello library" in Developer. If you see "Hello library (Not Installed)" and it's greyed out, the file isn't where `requires` says, or it has no code for the selected Compatibility Tool's architecture.

**Check the logs** after a launch. The run log says your library is being loaded:

    === NOTPROTON_HELLO will be loaded from /Users/you/.local/share/np-hello/hello.dylib ===

And the Wine log has what your library printed:

    hello: loaded into pid 41307
    hello: loaded into pid 41311
    hello: loaded into pid 41318

More than one line, but why?

## It loads into every Wine process

A running game is several processes: the game, but also Wine's helpers and anything the game itself starts (launchers, crash reporters, anti-cheat nonsense). Your constructor runs in each of them. For a HUD that means you need to work out whether you're in the process that draws before you do anything. Keep the constructor cheap, wait until you see something that you recognize, (such as the graphics library you intend to hook) being loaded. The plugin API documentation can help with that scenario.

## Rosetta and FEX CrossOver are not the same

Rosetta Wine is an x86_64 program and was built with the entitlement that allows `DYLD_` variables through. NotProton puts your library on `DYLD_INSERT_LIBRARIES` and macOS loads it as the process starts, the ordinary way.

FEX CrossOver is very different. Wine is an arm64 process and was not built with the entitlement that lets `DYLD_` variables through, so macOS rudely throws `DYLD_INSERT_LIBRARIES` away. So NotProton loads your library the hard way: the run script passes along a list of what to load in `NOTPROTON_PLUGIN_LIBS`, NotProton’s patched `ntdll` loads a small helper called `npload.so` (every prefix has a copy), and the helper calls `dlopen` on each path in order. Your library needs arm64 code.

There are some very important differences between Rosetta Wine and FEX Wine that a developer should keep in mind:

Timing: With Rosetta Wine, your constructor runs before Wine’s own `main`. Under FEX, it runs later, when Wine loads kernel32 into the new process.

Interposing doesn't work under FEX, but that’s okay - the plugin API documentation details a solution that works with both FEX CrossOver and the Rosetta variant: `redirect` swaps the pointer an image uses to call a function, which covers most of what people interpose for. 

## Full config

```ini
[NOTPROTON_KOSMICKRISP]
label       = KosmicKrisp (Mesa Vulkan)
description = Use Mesa's Vulkan-on-Metal driver instead of MoltenVK. Experimental.
inject      = 1
requires    = .local/share/kosmickrisp/libMoltenVK.dylib
env         = VK_DRIVER_FILES=~/.local/share/kosmickrisp/icd.json
env         = KK_FAKE_GEOMETRY_SHADER=1

```
And we’re done.
