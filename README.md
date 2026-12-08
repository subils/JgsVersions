# JgsVersions

Latest version numbers for [JGS Store](https://jgs-store.com) FiveM resources.

Each resource compares its installed version with the one in its file here, so
server owners know when an update is out and what it fixes.

| Resource | File |
| --- | --- |
| jgs-chat | [`jgs-chat.json`](jgs-chat.json) |
| jgs-pause | [`jgs-pause.json`](jgs-pause.json) |

```json
{
  "version": "4.3.1",
  "notes": "fix: optimization, bugs & fivem new version error fix"
}
```

To publish a release, bump `version` and write the `notes` in the resource's
file. Keep the file names and keys as they are: released resources fetch them
by path.
