You have a game that doesn’t start, you diagnosed why, the fix is four bytes. You could patch the files on disk, but that can introduce problems with other games (if the files are Wine components) or be removed when the game updates (if it is a game component) and replacing files on disk is conceptually gross regardless. If only there was a better way! *cue infomercial music*

The above scenario is what the `patch` field is for. You describe a sequence or pattern of bytes to find and what to turn some of them into, and NotProton does it in the game's memory each time the game runs.

This is the wrong tool if: 

- The change needs logic. Consider a library and the plugin API, refer to the plugin API documentation.

- You have a whole rebuilt DLL. That's a variant, refer to the documentation on variants.

## What a patch looks like

```ini
patch = winegstreamer.dll: 31 d2 e8 ?? ?? ?? ?? 85 c0 75=eb
```

Before the colon is the **component**: the file name of the thing to patch. After it are the bytes, in hex, separated by spaces. Each byte uses one of three forms of syntax:

| Syntax | Meaning |
|---|---|
| `85` | This byte must be `85` |
| `??` | Any byte |
| `75=eb` | This byte must be `75`, and gets changed to `eb` |

So the line above reads: find `31 d2 e8`, then any four bytes, then `85 c0 75`, and change that last `75` to `eb`. In x86 terms that is "xor edx,edx; call something; test eax,eax; jne" with the `jne` turned into an unconditional `jmp`. The four wildcards are the call's target, which moves every time the DLL is rebuilt and so can't be part of the pattern.

A pattern has to have at least four fixed bytes (a `XX=YY` counts as fixed), at least one `XX=YY`, and at most 128 bytes. 

A patch is applied only if its pattern is found **exactly one time** in the component's code. If a row has several `patch` lines for the same component, all of them need to pass the ‘pattern is found exactly one time’ test or none of the patches will be applied to the target. 

Writing a patch is mostly the work of choosing enough surrounding bytes to be unique while wildcarding the bytes that change from build to build (call targets, jump distances, stack offsets). 

This system was designed with the workflows and skills of the actual people who currently develop per-game-specific compatibility fixes in mind. I will provide more flexible tools in the future.

## Patching across CrossOver versions

Two CrossOver builds may compile the same check slightly differently. If you must, you can give alternatives, separated by `|`:

```ini
patch = winegstreamer.dll: 31 d2 e8 ?? ?? ?? ?? 85 c0 75=eb | 45 31 c0 e8 ?? ?? ?? ?? 85 c0 75=eb
```

You can specify up to four alternatives. The exactly-once rule is applied to alternatives together. To be more clear: in any one component, one of your options (one of your four) must match once and the others must not match.

## Multiple architectures

If you read my example DLL name and started screaming, you can calm down now. Yes, you can specify a DLL more specifically than just ‘the name’. 

```ini
patch = winegstreamer.dll/x86_64: 31 d2 e8 ?? ?? ?? ?? 85 c0 75=eb
patch = winegstreamer.dll/arm64:  e0 03 13 aa ?? ?? ?? 94 60=1f 00=20 00=03 34=d5
```

Our (fake) patch now applies to both the x86_64/Rosetta version of CrossOver’s winegstreamer.dll and the arm64/FEX version. You can also target a 32 bit component that is loaded by a game process, the ‘tag’ for that is i386. If you leave the tag off, the patch is tried on every architecture. For CrossOver’s components, that’s almost always a mistake.

## Yes, you can patch game components

You can patch:

Wine’s DLLs. 

The game’s executable(s) and DLLs. 

macOS libraries that are loaded by Wine, such as D3DMetal or libMoltenVK.dylib (though you probably should offer a variant of MoltenVK instead). Patching macOS libraries is only applicable to Rosetta. 
## An example

Suppose you have found that a game will not play cutscenes because of one goofy conditional jump in `winegstreamer.dll`. You identified this issue and you want to write the patch:

1.	**1. Find the bytes.** Load the binary into your disassembler of choice, find the instruction, document it and its neighbors. 

2.	**2. Write the conf.** Save this as `~/Library/Application Support/notproton/plugins/70-videofix.conf`:

```ini
[NOTPROTON_VIDEOFIX]
label       = Intro video fix
description = Stops winegstreamer rejecting the game's intro videos.
group       = My Fixes
patch       = winegstreamer.dll/x86_64: 31 d2 e8 ?? ?? ?? ?? 85 c0 75=eb
```
**3. Check it before launching anything.** NotProton has a tool for this, `patchcheck`.

Run this against a copy of the NotProton source:
```sh
make patchcheck
out/patchcheck ~/Library/Application\ Support/notproton/plugins/70-videofix.conf
```
Patchcheck reads your same file with the same logic a game launch via NotProton uses and then looks through every runner you have installed for files with your component names and reports what a launch would do:

```
NOTPROTON_VIDEOFIX
  patched      crossover-27.0.0.41303: lib/wine/x86_64-windows/winegstreamer.dll (patch 1 at +0x1107)
  left alone   crossover-26.3.0.39832: lib/wine/x86_64-windows/winegstreamer.dll (patch 1 is found 0 times, not once)
```
The statuses are `patched`, `left alone` (with the reason, usually a good one), `skipped` (the component is there but your patch does not apply to the architecture of the version of CrossOver - ‘your patch is x86_64 only and the version of CrossOver is arm64’) and `missing` (the file you specified is not present).

If your patch is applied against a game component and not a Wine component:

```sh
out/patchcheck 70-gamefix.conf "/path/to/steamapps/common/Some Game/Game.exe"
```

**4. Launch Steam, turn on your fix, launch the game.** Read the logs. Make sure the log matches the patch check result. 

Patches are applied by a tool called plugin-host. It is located at ~/Library/Application Support/notproton/plugin-host.dylib. When at least one active row has `patch` lines or loads a Windows DLL, the launch script loads plugin-host into the game the same way it loads your own macOS libraries.

Plugin-host is *not* loaded unless a user enables a plugin that uses it.

Every line written to the Wine log that is from plugin-host starts with plugin_host[pid]. 

## Debugging

Help, nothing about plugin-host is in the Wine log: The component was never loaded. Make sure your patch is enabled and that the component you are patching is loaded by the game in question. Also check that your patch’s architecture tag matches the version of CrossOver you are using.

**"left alone … found 0 times".** Your bytes aren't found in the component. Check your patch and check the architecture of the version of CrossOver you are using versus the architecture of the version you built the patch against.

**"left alone … found 2 times".** You need to make your patch more precise. :(
