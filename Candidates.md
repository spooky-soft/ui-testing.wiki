To qualify for Igor and similar projects, the UI framework needs to:

* Compile to major platforms (Win/Mac/Lnx/iOS/Andrd)
* Have bindings/interoperability for Rust (can probably jerry-rig something if it has C++ bindings)

Some factors that weigh in a framework's favor are:

* Popularity (I'm gonna need help, after all)
* Size
* Performance
* Having web app options (so I don't have to re-create the online demo from scratch)
* Ease of use

To be honest, after gathering the information for all of this, it seems like Flutter is the obvious choice, *maybe* Tauri depending on how painful it is to set up the FFI bindings for Flutter. I'll leave this here, in case I decide I really need to get into the weeds on what I want to use.

# [Flutter](https://github.com/flutter/flutter)

Popularity: 140k⭐

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ✔

Notes: Needs Rust🦀 bindings

# [Yew](https://github.com/yewstack/yew)/[Tauri](https://github.com/tauri-apps/tauri)

Popularity: 21.4k⭐/39k⭐

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ✔

Notes: Not yet mobile📱

# [Sciter](https://sciter.com/)

Popularity: Closed Source

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ❔

Notes: Needs Rust🦀 bindings; Web app shouldn't be too much extra work, since it uses HTML/CSS to declare its UI anyway

# [Noesis](https://www.noesisengine.com/)

Popularity: Closed Source

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ✔

Notes: Needs Rust🦀 bindings

# [Dear ImGui](https://github.com/ocornut/imgui)

[Rust Bindings](https://github.com/imgui-rs/imgui-rs)1.7k⭐

Popularity: 38k⭐

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ❌

Notes: Not yet iOS🍎

# [Nuklear](https://github.com/Immediate-Mode-UI/Nuklear)

[Rust Bindings](https://github.com/snuk182/nuklear-rust)327⭐

Popularity: 5.6k⭐

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ❌

Notes: Not yet iOS🍎

# [GuiLite](https://github.com/idea4good/GuiLite)

Popularity: 6.2k⭐

Performance: [TODO]

Size: [TODO]

DevX: [TODO]

Web: ✔

Notes: Needs Rust🦀 bindings