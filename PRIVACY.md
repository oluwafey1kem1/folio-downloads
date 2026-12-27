# Privacy

This describes Folio 3.2.

- **Your records stay on your phone.** There is no account, no adverts and no analytics.
- **They are kept out of Google's cloud backup.** On Android 12 and later, a direct transfer to a new phone may carry them.
- **Statements are read on the phone.** The file and its text are not sent anywhere. Folio's working copy is deleted when reading ends, and
  a password is used once and not saved.
- **There is no app lock yet.** Anyone who can unlock your phone can open Folio.

## When it goes online

| For | Where | What is sent |
|---|---|---|
| Exchange rates, while you view amounts in a currency they were not recorded in | [Frankfurter](https://frankfurter.dev), or [Currency API](https://github.com/fawazahmed0/exchange-api) if it does not answer | A request for rates. Nothing about you or your records. As with any website, they can see your internet address |
| Looking for a newer version when you open Folio, at most twice a day. Settings > Updates turns it off | This page on GitHub | A request for the version file, and for the app when you tap Update. Nothing about you or your records. As with any website, GitHub can see your internet address |
| Connected accounts, only if you set up a server of your own | That server | Not usable yet: it is not connected to a live bank service |

## Permissions

| Permission | Why |
|---|---|
| Notifications | Reminders. Folio works without it |
| Internet, network state | The uses above |
| Install apps, update without asking | Only to install newer versions of Folio itself, when you tap Update |
| Run at startup | To set reminders again after a restart |
| Wake lock, foreground service | Drawing the home screen widgets |

It does not ask for your contacts, location, messages or files. It opens only a file or picture that you choose.

## Bug reports

Reports on GitHub are public. Do not include account numbers, statements or real amounts.
