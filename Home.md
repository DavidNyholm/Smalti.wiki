# smalti wiki

smalti is a C++20 GUI library for desktop applications that look like current apps without shipping a browser: self-drawn widgets, motion everywhere, no CPU when idle, Windows and Linux, MIT licensed, no third-party dependencies. The [front page](https://github.com/DavidNyholm/Smalti#readme) has the quick start; these pages have the rest.

- [Build and use](Build-and-use): requirements, presets, using smalti in a project, the examples
- [What it looks like](What-it-looks-like): the API in a few lines, and screenshots
- [Widgets](Widgets): every control and how it behaves
- [Layout](Layout): Column, Row, Grid, Spacer and Card
- [Themes](Themes): theme files: the format, every token, and how errors are reported
- [Events and threading](Events-and-threading): the event loop, callbacks, `post()`, motion
- [Memory and safety](Memory-and-safety): `Ref<T>`, removal, what is and is not promised
- [Text and fonts](Text-and-fonts): Inter, the TrueType reader, how text is drawn
- [Dependencies and supply chain](Dependencies-and-supply-chain): what the library uses and why nothing else
- [How it works](How-it-works): the layers, from widgets down to the screen
- [Performance](Performance): what it costs, measured
- [How it is checked](How-it-is-checked): tests, sanitizers, injected bugs, review rounds
- [Porting to a new platform](Porting-to-a-new-platform): the interface a new platform implements
- [Forking and contributing](Forking-and-contributing): where things live and how to change them
- [Branches and layout](Branches-and-layout): `main`, `beta`, and the file tree
- [Roadmap](Roadmap): v0.2 to v0.5 and beyond

These pages live in the repository under `docs/` and are copied to the GitHub wiki by `tools/publish_wiki.py`, so a downloaded or forked copy has them too.
