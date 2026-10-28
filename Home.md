# password-layout wiki

Background for people who want more than the [README](https://github.com/yesm1ke/password-layout#readme). Current work is in the [issues](https://github.com/yesm1ke/password-layout/issues), grouped in [milestones](https://github.com/yesm1ke/password-layout/milestones).

- [How it works](How-it-works): how terminal prompts and password fields are recognised, and how the layout is switched and restored.
- [Design decisions](Design-decisions): the scope and why things are built the way they are.
- [Which layouts count as Latin](Which-layouts-count-as-Latin): how Latin layouts are told apart, measured over all of xkeyboard-config.
- [Resource use](Resource-use): memory and CPU of the always-running service, and how they were measured.
- [Rust rewrite](Rust-rewrite): how 0.8.0 moved the service and the addon logic to Rust, the decisions, and how it was checked against 0.7.2.
