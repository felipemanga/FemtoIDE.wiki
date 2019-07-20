## Summary

In the same folder as IDE.exe, there's a `config.js` file.
This file is meant to be edited for your own customizations.

## Key Binding

FemtoIDE supports chord-style shortcuts, like Emacs.
To bind one or more functions to keys, use the `bindKeys` function.
As an example, the following makes two bindings:
```javascript
APP.bindKeys("global", {
    "C-M-f": APP.beautify,
    "M-c M-d": _=>APP.log("Hello World")
});
```
The first binds the `beautify` function to Control + Meta(alt) + F.
The second makes a function that prints a message when you press Meta + C, then Meta + d.

Acejs will occasionally block certain shortcuts. For the IDE to hear them, 
you need to disable Acejs's binding in `onCreateACE`, like this:
`ace.commands.bindKeys({ "ctrl-y":null })`;

