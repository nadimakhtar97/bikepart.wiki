# Live sync and phone enrollment

Enrollment connects **this installation of BikePart** to the **correct shop’s live sync**. Signing in tells BikePart who you are. Enrollment also checks that the account can access the shop and that its active sync setup matches the data on the phone. BikePart normally tries to enroll automatically when those checks pass. There is no separate enrollment button in **Sync status**.

## What “6 edits waiting to enroll” means

Six local changes are waiting for enrollment before they can be sent to the shop. They may already show on this phone even if Firestore or another phone has not received them. This counts edits, not necessarily six different products.

| What Sync status says | What it means |
| --- | --- |
| **Live sync is not active yet** | The app has not verified an active sync setup for the current shop and data. The screen alone does not explain why. |
| **This phone is not enrolled for live product edits** | This installation cannot send its held edits through live sync yet. |
| **Edits waiting to enroll** | Changes are saved on this phone and held until it can join the matching shop. |
| **Photo sync needs attention** | Photo and Google Drive access need a separate check. |

Stock changes and offline sales have separate counters. Zero in those rows does not mean the product-edit queue is empty.

## What to do

1. Get online, open BikePart, and check that you are signed in with the account for the intended shop. Confirm you opened the right build: test and normal shop data must stay separate.
2. Reopen **Sync status** and check live sync and enrollment. The queue may take more time to drain after enrollment. Verify that the change reaches the other device rather than assuming it did.
3. If live sync is still not active, ask the shop admin to check the shop’s sync setup and your membership. Don’t clear app data, reinstall, switch shops to force sync or edit internal Firestore sync records. This can put edits that exist only on this phone at risk.

**Assign this phone** under **Offline checkout stock** reserves checkout stock for a phone. It does not enroll product edits.

For maintainers: [How BikePart sync works](https://github.com/nadimakhtar97/bikepart/blob/develop/docs/sync/live-sync-explainer.md) and [rollout guide](https://github.com/nadimakhtar97/bikepart/blob/develop/docs/sync/live-rollout.md).