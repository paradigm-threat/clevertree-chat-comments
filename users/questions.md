# Questions

- `jake.peacock` and `jakepeacock` are different author strings, so they have two UUIDs. Are they one person?
- `protricity` and `Protricity` were folded to one UUID because they are the same name. `Prot` and `Ari` were not. Are either of those the same person as `protricity`?
- `guest` is a stored author name, one UUID on every channel, not the per-channel anonymous id. `guest123` and `guest1234` stayed separate. Is `guest` one person?
- `pbot`, `system-bot`, `feedbackbot`, `github`, and `test_user` are filed as named authors. Should bot accounts stay in the user list?
- Join lines and username-only posts are `other` on every channel. That filing is high confidence. The `other` summary stays low because it is a holding label. Should a later batch keep that label?
- The per-channel anonymous UUIDs in `users/backlog-anonymous.json` are a one-time backlog map. Live traffic must not mint anonymous ids per channel.

## Standing filing answers

Filing-bucket and room-thesis answers for the refile pass live in comments-root `rules.md`. Identity questions above are still open — do not remint UUIDs until answered.

