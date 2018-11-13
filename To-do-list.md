**Last updated:** Nov 13 2018

***

We need to verify that the hook for LeveledActor respawns actually catches respawns only, and not loads in general. Easiest way to test is to go to a cell with a LeveledActor, leave, PCB, and return, and see if the hook fires (it shouldn't).

***

The current design for DetectionInterceptService makes it possible for a handle to leak. Let’s say you make a MagicEffect that blinds an actor on-apply and un-blinds them on-finish. If this gets cast on a LeveledActor and that actor respawns, then yes, they’ll be properly un-blinded, but the handle will leak, because the script that was keeping track of it ceased to exist. (A LeveledActor’s respawn does not fire OnEffectFinish!) We can invalidate the handle, but it will still be a zombie handle.

The best way to handle this is to abandon the handle and refcount system entirely. Just have scripts supply a persistence form and a string tag, and use the string tag for registering and unregistering. Don’t bother trying to handle concurrency within a string tag: don’t refcount the tags, and if a LeveledActor resets, throw out all tags associated with it. Make concurrency the responsibility of a scripter. This strikes the best balance between fixing issues, and moving responsibility for issues to the scripter in a way that isn’t an unreasonable imposition.

***

Detection hook -- can we just... patch *after* the ESODeath hook, to avoid a conflict there? That'd be the optimal way to do it. Shouldn't make people choose between my own mods.

***

Can we make it possible to set a cell’s lighting template?

It'd be cool to add a CobbAPI-dependent cell editor to Cobb Positioner's MCM. Features we'd need are the ability to get a list of all lighting template forms (to show a dropdown), and the ability to cache lighting templates' editor IDs during load (so the dropdown can show names). The game doesn't store editor IDs for many forms, so we'd need to patch BGSLightingTemplate::LoadForm to cache the editor IDs in an unordered_map<UInt32, std::string> somewhere (ideally a singleton with a different map for each form type we bother patching in this manner).

***

Refine all of the String APIs, and remove any that don’t make sense for internationalization (or at least give them names that clearly communicate that they're for English, e.g. AsciiSort).

Papyrus strings are stored in ES[LPM] files as UTF-8. Not sure how string constants are handled when using the Papyrus Compiler.

Dummy out the regex stuff. We need to rethink how we approach the case-insensitivity problem.