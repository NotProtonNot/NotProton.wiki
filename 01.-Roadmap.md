Hello!

This is a partial roadmap for NotProton. I want to share what I am working on without making specific promises about when these things will arrive. 

**Short term roadmap:**

The base feature set of the plugin system has shipped in 1.3.0. I'll be taking a couple days off now, minus any urgent bug fixes and support for new versions of Steam and CrossOver, as they become available. Once those few days are over....

I have some more plugin work, but small mostly stuff. Work to allow a plugin to specify a specific CrossOver version as being what it was tested against and show a warning if the version is newer/older (and to specify which of those it wants an alert shown for - generally 'newer') to the user. This is intended for plugins that fix game-specific issues, since a CrossOver update may solve the issue in question the correct way.

I will be adding in a UI to _install_ plugins inside of NotProton and reworking the plugin UI in the app, which is horrid and very temporary. 

User control over default plugin settings will come as well. A user will be able to go into Settings - Compatibility and say 'I want all game specific fixes from X developer to run by default for games that need them' and to pick specific plugins that they want enabled on all games, which is useful for controller-related plugins. Currently, the plugin system is _early_. The reason this functionality is missing from the UI in 1.3.0 is that I don't have a way to verify that the developer is who they say they are - that a new plugin that shows up in the same developer's name should be trusted as having came from the same source, but I am working on inoffensive ways to solve that problem. 

With that out of the way - it sounds like more work than it is....I'm going to pay down a lot of technical debt. Parts of NotProton are implemented in ways that were expedient at the time but are a burden to me now - some parts will get partial rewrites, one component will get an entire rewrite. All existing functionality will be maintained, this isn't really a user facing change.

I want to solve the known outstanding annoyances. I'm going to do more work on outstanding controller issues. As part of the work on 'paying down technical debt', I plan to fix the numerous issues with Big Picture mode.

Also, NotProton will finally become a signed application. My current plan is to deal with Apple developer paperwork in late December/early January. 

**Medium term Roadmap:**

**Native macOS full screen**:  I have a clever, experimental plugin that fixes a _long_ running annoyance of mine. I have a way to create a macOS full screen 'game space' for a game, at the time the game starts. I also have a way for a user to set the maximum resolution that the game sees _without_ modifying the resolution of the Mac itself. It's quite cool. It's reasonably far along in development. A big lift, but is high on my want list as it improves QOL quite a bit. No more SwitchResX. Games will not black out monitors that they are not running on. It's nice. I haven't touched this codebase in a while - I've been busy with the plugin system work - but the work will resume.

**Launch options box overflowing with NotProton stuff**: This one has taken much too long to get to, but it will happen, I will address it. Plugins just make the issue with the 'tiny box with a ton of important text in it' so much worse. I am still thinking of how I want to solve this problem without breaking intended functionality. Currently, my plan is to make the box bigger. Dumb fix, but it's the easiest one to design - I don't want to remove functionality that users rely on...