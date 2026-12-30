# viewmodel

[view-model-contract.md](view-model-contract.md) (task B10): for each kept screen (onboarding and unlock, accounts and
assets, send and review, receive, activity, settings with the endpoint lists, backup, Matrix chat in every build; the
SCaaS screens only in the `scaas` build) its lists and roles, its actions with named parameters, its events and the states
of its flow. No Qt, Flutter, Rust or TypeScript type appears in it; all four front-ends implement the same names.

Source: the Status desktop and mobile app, read as source at upstream commit `0c1b85ece5` (QML layouts, stores,
storybook pages, and the models of its Nim side), never screenshots; the stub inventory of the Qt front-end (task B9);
the SCaaS SDK, app cores and terminal UI for section 12. The contract is written in our own words and names no
toolkit; its Appendix A records per screen which files it was learned from, what was left out and why, and which files
would be worth a close port (owner 2026-12-29, D35: such a port is an MPL-2.0 file of its own; none exists). One
contract serves the desktop and the phone (D36).

Planned here (owner 2026-11-27, D24, D30; the Rust plan's group VM): the Rust crate `app-viewmodel` (view-model types and
a shared presenter; TypeScript by ts-rs, Dart by flutter_rust_bridge, a C header by cbindgen with named-field JSON values
for Qt, Rust directly for Dioxus and the SCaaS terminal UI; `VM_VERSION` and feature bits checked at open) and the flow
fixtures, `flows/<screen>/<name>.json`, which every front-end replays and which the SCaaS terminal UI replays at a pinned
`scaas-app` commit.
