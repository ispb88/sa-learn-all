# sa-learn-all

Nightly SpamAssassin Bayes training for a cPanel account, from the account's own mail folders.

Users already sort their mail: they move spam into the **spam** folder and file real mail into
folders. `sa-learn-all` turns that sorting into Bayes training:

| Folder | Learned as |
|---|---|
| `spam` | spam |
| any other folder (Archive, Sent, project folders…) | ham |
| `Trash` | skipped |
| `INBOX` | skipped (unsorted, so it would teach the wrong thing) |

It is incremental: each run learns only messages moved or re-flagged since the last successful run,
so a nightly run is usually a few dozen messages, not the whole mailbox. The first run learns
everything received in the last 365 days.

## Install (server-wide, one copy for all accounts)

```sh
install -m 755 sa-learn-all /usr/local/bin/sa-learn-all
```

On **CloudLinux with CageFS**, users run the copy inside the CageFS skeleton, so CageFS has to know
about the script (and the `sa-learn` it calls). Create `/etc/cagefs/conf.d/sa.cfg`:

```ini
[sa]
paths=/usr/local/bin/sa-learn-all, /usr/local/cpanel/3rdparty/bin/sa-learn, /var/cpanel/locale
comment=SA
```

then run `cagefsctl --force-update`. After any later edit of the script, refresh its copy:

```sh
echo /usr/local/bin/sa-learn-all | cagefsctl --update-list
```

Then check as a user that the copy matches: `md5sum /usr/local/bin/sa-learn-all`.

## Enable for an account

Add to the account's crontab (stagger the minute across accounts; each `sa-learn` call takes
about a second to start):

```
0 0 * * * /usr/local/bin/sa-learn-all >/dev/null 2>&1
```

SpamAssassin's Bayes filter only starts scoring once it has learned at least 200 spam and 200 ham
messages (`sa-learn --dump magic` shows the counts).

## Settings

All optional, as environment variables in the cron line:

| Variable | Default |
|---|---|
| `SA` | `/usr/local/cpanel/3rdparty/bin/sa-learn` |
| `PREFS` | `~/.spamassassin/user_prefs` |
| `STAMP` | `~/.spamassassin/sa-learn-all.stamp` (delete it to relearn the last `MAX_AGE_DAYS`) |
| `SPAM_FOLDER` | `.spam` |
| `TRASH_FOLDER` | `.Trash` |
| `MAX_AGE_DAYS` | `365` |

## Notes

- How "changed since the last run" works: moving a message between folders or changing its flags
  renames the Maildir file, which updates its ctime (mtime stays at the received date). The stamp
  file's time is taken before scanning, so mail that arrives mid-run is not missed, and the stamp
  only advances if learning succeeded.
- Old tokens are expired by SpamAssassin itself (`bayes_auto_expire`, on by default); the script does
  not run `--force-expire`.

## License

MIT
