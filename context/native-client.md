# Native clients

How the reference architecture reaches a person's own machine, beside the browser
([web client](web-client.md)). One experiment has answered,
[spike-rust-clients](https://github.com/JaimeStill/spike-rust-clients/blob/main/context/README.md), in
December 2026: a desktop client for Mikoshi in Rust, built by a team of agents on crates of its own.

## What it settled

- **A native client can stand on layers like Web Elemental's.** 23 crates in nine layers, with the UI
  framework beneath one of them, carry a client that matches 93 of the 94 features the web client had; the
  94th differs by choice.
- **The rules for Rust are a draft standard,** Rust Elemental, in the architecture repository. The crates
  stay in the experiment's repository until a second client uses them.
- **Agents can build an app of this size with one person deciding.** What that takes goes into marathon.

## What it didn't

- **A second client on the same crates.** Only Mikoshi's stands on them, and Rust Elemental stays a draft
  until another does.
- **Phones, signed installers, and daily use on Windows and macOS.** The crates build for
  all of them, and typing on Android's own keyboard never worked in a test.
- **Whether six rules for interfaces hold on the web too.** They are on a page of Rust Elemental's, and move
  to the architecture's principles if Mikoshi's web client shows them.

What someone has to know before building on the crates is in the experiment's open issues, labeled
`known-limit`.
