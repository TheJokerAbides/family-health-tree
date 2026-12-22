# Family ♥ Tree

Map a family's medical history, trace a condition through it, and switch to any person's point of view.

Live site: https://thejokerabides.github.io/family-health-tree/

Part of the [LifeLedger apps](https://thejokerabides.github.io/pour-ledger/).

Everything is in `index.html`; there is no build step.

## Your data

- Without signing in, what you enter is saved only in your own browser. It is never sent to GitHub.
- Signed in with Google, it is saved in Firestore in the `lifeledger-clone` project, the same one the LifeLedger apps use. The tree's owner chooses which Google accounts can view or edit it. Whoever administers the Firebase project can also see the data.
- To move or share a tree, use **Share and back up** to save a file, then load it in another browser. Loading merges by person and keeps the most recently edited record.
- **Export** saves the tree as a PDF or image, and any person's family history as a one-page summary for a doctor, a full PDF or a text file.
- **Ask a family to connect** links two people's trees live through a couple. Each tree stays separate, the other family's people are view only, and either owner can disconnect. Only the two tree owners see across the link.
- To join two families, such as after a marriage or a child, use **Connect a family** and load the other family's backup file, or link people already in the tree.
- Backup and export files are not encrypted. Don't commit them to this repository.

This is a record-keeping tool, not medical advice.

## Database setup

`firestore-rules.txt` is the full set of Firestore rules for the project, covering the LifeLedger apps too. Changing the file here does nothing by itself: paste it into the Firebase console and publish it. Until then the app detects that it's missing and keeps everything in the browser.
