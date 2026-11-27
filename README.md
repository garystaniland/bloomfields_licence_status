# Bloomfields ERP licence status (kill switch)

This repository holds one file, `licence-status.txt`, which Bloomfields ERP servers read every hour from:

https://raw.githubusercontent.com/garystaniland/bloomfields_licence_status/main/licence-status.txt

It lists the licence ids that are switched off, signed with the IT provider's private key. It is public on purpose: it contains no secrets, and nobody without the private key can make a valid one. Editing it by hand makes it invalid.

**Do not edit it here.** Change it with the Bloomfields Licence Tool on the IT provider's PC:

```powershell
blf-licence switch-off    # every licence goes read-only within about an hour
blf-licence switch-on     # undo
blf-licence status        # what is switched off now
```

The tool signs the file, commits and pushes it. See `docs/GUIDE.md` in the (private) `bloomfields_license_tool` repository.
