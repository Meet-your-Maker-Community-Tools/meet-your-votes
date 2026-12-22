# Meet your Votes

Keep track of your raids and votes in the building contests of the Meet your Maker community on Discord.

Open it: <https://meet-your-maker-community-tools.github.io/meet-your-votes/>

The page comes with the latest contest: its theme and every submission, with links to the posts.
It keeps your votes in your browser. Use **Save to file** to keep them between sessions. A new
version of the page never replaces your votes: it asks before it adds new submissions or links.
**? Help** on the page explains the rest.

## This repository

This repository only hosts the page. `index.html` is built by Meet your Toolkit: do not edit it here.

To update the page, for example when voting starts on a new contest:

1. In meet-your-toolkit, change `tools/votes/latest-contest.myv` and commit.
2. Run `node build.mjs votes`.
3. Copy `Meet-your-Votes.html` into this repository as `index.html`.
4. Commit and push to `main`. GitHub Pages publishes it within a few minutes.

## Credits

- Made by Casket for the Meet your Maker community.
- Font: [Teko](https://fonts.google.com/specimen/Teko) by Indian Type Foundry, SIL Open Font License 1.1
  (`Teko-OFL.txt`).
- Template art (the badge, the orange texture and the teal background): from the Meet your Winners PSD
  files by [The Todd](https://thorsten-binder.de/about-me).
- Icons: the accolade, HRV and GenMat emojis of the Meet your Maker Discord server.
- Style reference: Meet your Maker UI work by Tara Ogaick,
  [taraogaick.com/meet-your-maker](https://www.taraogaick.com/meet-your-maker).
- Meet your Maker and its art belong to Behaviour Interactive. This is a fan project: Behaviour did not
  make or endorse it, and it makes no money.
