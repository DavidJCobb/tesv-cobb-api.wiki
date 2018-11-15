**Last updated:** Nov 13 2018

***

DetectionInterceptService needs testing now that it's been rewritten.

***

Detection hook -- can we just... patch *after* the ESODeath hook, to avoid a conflict there? That'd be the optimal way to do it. Shouldn't make people choose between my own mods.

***

Finish testing the String APIs. We should have at least one custom-written test using Chinese and Latin characters added to a string property via the VMAD (e.g. a regex with Chinese in it, so we can be sure that UTF-8 iteration works).

***

The EditorID hack -- we should probably patch TESForm::GetEditorID for the relevant subclasses, and not just TESForm::SetEditorID.