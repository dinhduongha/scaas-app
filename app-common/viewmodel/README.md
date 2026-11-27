# viewmodel

[view-model-contract.md](view-model-contract.md) (task B10): for each kept screen (onboarding and unlock, accounts and
assets, send and review, receive, activity, settings with the endpoint lists, backup, Matrix chat in every build; the
SCaaS screens only in the `scaas` build) its lists and roles, its actions with named parameters, its events and the states
of its flow. No Qt, Flutter, Rust or TypeScript type appears in it; all four front-ends implement the same names.

Source: the QML of the Status desktop app, read as source (layouts, stores, storybook pages and stubs), never
screenshots, and the stub inventory of the Qt front-end (task B9). The contract is written in our own words: it copies
no Status file or text and is no translation of one (owner 2026-11-27).
