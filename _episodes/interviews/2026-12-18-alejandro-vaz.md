---
title: "SmallVec and Sustainable Rust Maintenance with Alejandro Vaz"
date: 2026-12-18T10:00:00Z
file: https://audio.rustacean-station.org/file/rustacean-station/2026-12-18-alejandro-vaz.mp3
duration: "30:52"
length: "74100227"
#reddit: (leave blank on initial publish, amend with link and uncomment this line after Reddit thread has been posted)
---

Allen Wyma talks with [Alejandro Vaz](https://github.com/alejandro-vaz), the maintainer of [SmallVec](https://smallvec.rs/), about how inline storage can spare a heap allocation, why v2 required a rewrite, and what it takes to maintain a crate used throughout the Rust ecosystem. They discuss designing around invariants, handling panics in a collection, and funding a second maintainer.

[Watch the episode on YouTube](https://youtu.be/tNt1HlnjSrk).

## Contributing to Rustacean Station

Rustacean Station is a community project. Get in touch if you'd like to suggest an episode or offer your services as a host or audio editor.

- Twitter: [@rustaceanfm](https://twitter.com/rustaceanfm)
- Discord: [Rustacean Station](https://discord.gg/cHc3Gyc)
- GitHub: [@rustacean-station](https://github.com/rustacean-station/)
- Email: [hello@rustacean-station.org](mailto:hello@rustacean-station.org)

## Timestamps

- [@00:00] - Rustacean Station intro
- [@00:10] - Introducing Alejandro Vaz and SmallVec
- [@01:12] - SmallVec's origins in Servo and Alejandro's path to maintenance
- [@02:00] - When to use SmallVec instead of Vec
- [@05:01] - Inline storage and spilling to the heap
- [@07:21] - Taking over v1 and splitting up the codebase
- [@09:00] - The v2 rewrite and migration from v1
- [@11:12] - What happens after a spilled vector shrinks
- [@12:38] - Where SmallVec is used
- [@13:22] - Designing around invariants
- [@14:46] - Idiomatic Rust and performance
- [@16:19] - Unsafe code, memory leaks, and safety comments
- [@18:11] - Panic safety, retain, and cleanup guards
- [@22:53] - Dependency risk and open-source maintenance
- [@23:46] - Funding a second SmallVec maintainer
- [@25:35] - The v2 API and const traits
- [@28:33] - The v2 release candidate and closing thoughts

## Referenced resources

- [SmallVec website and maintenance campaign](https://smallvec.rs/)
- [SmallVec on crates.io](https://crates.io/crates/smallvec)

## Credits

Intro Theme: [Aerocity](https://twitter.com/AerocityMusic)

Audio Editing: [Plangora](https://twitter.com/plangora)

Hosting Infrastructure: [Jon Gjengset](https://twitter.com/jonhoo/)

Show Notes: [Plangora](https://twitter.com/plangora)

Hosts: [Allen Wyma](https://twitter.com/allenwyma)
