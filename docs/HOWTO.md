# MP Assistance: How To

A start-to-finish guide for raising Parity Manager issues from the scraper results, adding Mobile App issues from phone
screenshots, and checking what was saved. For the full detail see `README.md`.

**Contents**

- [Installing MP Assistance (first time)](#installing-mp-assistance-first-time)

1. [Before you start](#1-before-you-start)
2. [Opening the app and signing in](#2-opening-the-app-and-signing-in)
3. [Choosing the chain and the daily limits](#3-choosing-the-chain-and-the-daily-limits)
4. [Upload tab: raising web issues](#4-upload-tab-raising-web-issues)
5. [Mobile App tab: raising app issues from phone screenshots](#5-mobile-app-tab-raising-app-issues-from-phone-screenshots)
6. [QA tab: checking what was saved](#6-qa-tab-checking-what-was-saved)
   - [QA Fixes tab: correcting issues marked Problem](#qa-fixes-tab-correcting-issues-marked-problem)
7. [Good to know](#7-good-to-know)
   - [Installing and updating](#installing-and-updating)
   - [If the Mac will not open the app](#if-the-mac-will-not-open-the-app)
8. [If something goes wrong](#8-if-something-goes-wrong)

---

## Installing MP Assistance (first time)

Do this once on each computer, to get the app onto it. It takes about two minutes, and after it the app keeps itself up to date. Signing in and using the app
start at section 2.

1. Open **Terminal**: press **Cmd + Space**, type `Terminal` and press Return.
2. Copy this whole line, paste it into Terminal and press Return:

```
cd ~/Downloads && curl -L -o mp.zip "https://github.com/hendrikusprinsloo-ux/mp-assistance/releases/latest/download/MP-Assistance.zip" && unzip -qo mp.zip && open "MP Upload tool/MP Assistance.app"
```

3. Wait. The line downloads the app, unpacks it into your **Downloads** folder as a folder called `MP Upload tool`, and opens it. The first start sets itself up, so
   it is slower than later ones. A Terminal window opens and stays open while the app runs; do not close it.
4. When the app's windows appear, carry on at [section 2](#2-opening-the-app-and-signing-in).

**Next time:** open the app by double-clicking **MP Assistance.app** inside that `MP Upload tool` folder. Each time it opens it installs any new version first, so
there is nothing to download again. Keep the folder where it is: if you move it, delete the hidden `.venv` folder inside it first and the app rebuilds it.

**Running the line again** reinstalls the app over the same folder. Your settings, daily record and sign-in are kept, since they are not part of the download.
It is also the fix if the folder was deleted or damaged.

**If it does not work**
- **The Mac offers to install command line tools:** click **Install**, wait for it to finish, then run the line again.
- **The Mac says the app cannot be opened, is damaged, or nothing happens:** see [If the Mac will not open the app](#if-the-mac-will-not-open-the-app).
- **"command not found" for `unzip` or `curl`:** the line was probably not pasted whole. Paste it again, as one line.
- **macOS says Terminal cannot use the folder:** allow it under System Settings > Privacy & Security > Files and Folders, then open the app again.
- **Anything else:** copy the last lines Terminal printed and send them to whoever looks after the app.

[Back to contents](#mp-assistance-how-to)

## 1. Before you start

Have these ready each time you work:

- **The app installed** (see [Installing MP Assistance](#installing-mp-assistance-first-time)) and **Google Chrome**. The app drives your own Chrome, so nothing else is downloaded.
- **The scraper's results file** (`results_YYYY-MM-DD_HH-MM-SS.csv`) **together with its screenshots in the same folder**, or the scraper's zip of the run. A results file
  from a colleague works too, because the tool finds the screenshots by file name next to the CSV.
- **Your sign-ins:** Parity Manager, and the Google account of your Lighthouse login for Chrome (section 2 explains where each goes).

[Back to contents](#mp-assistance-how-to)

## 2. Opening the app and signing in

1. Double-click **MP Assistance.app** (or `start.command`).
2. Two Chrome windows open: the **Parity Manager login** and the **tool window** (no address bar). The windows are not moved on
   their own: open the **1. Chrome** section (it starts folded) and click **Arrange windows** to put the tool window on the left half of the screen and Parity Manager on the right.
3. **Check you are signed into Chrome with your Lighthouse profile.** Look at the top-right corner of the **Parity Manager** window that opened:
   - If it shows your picture or initial and your Lighthouse (`mylighthouse.com`) Google account, you are set.
   - If it shows a different account, or a plain "Sign in" or person icon, click that icon, choose **Sign in** (or switch account) and sign in with your
     **Lighthouse Google account**, the same one you use for your Lighthouse logins. If Chrome asks whether to turn on sync, either answer works.
   - Do this first: the Lighthouse pages (such as the Geoinsight screenshots) only open properly from that profile. It is saved, so you normally only do it once per computer.
4. Sign in to Parity Manager in the same window. The tool window waits and carries on by itself once you are signed in (if the login window gets lost, click
   **Open the login window**; **Check again** looks again straight away). Under its message it shows
   **which Google account the tool's Chrome is signed into**, so you can confirm step 3 worked: it should read "Chrome is signed in as" your Lighthouse address.
   If it shows another address, or says no account, go back to step 3. The app only tells you; it does not stop you continuing.
5. After sign-in the app takes you through three short steps. Details are in section 3.
   - **Choose today's results file:** click **Choose file…** and pick the results CSV, or the scraper's zip of the run (it is unpacked next to the zip), or click **Load latest results** for the newest file in your default runs folder
     (if a default runs folder is set, the newest file is already filled in). Under the file name the app shows the chain it found, for example "Chain: Choice (found from the scraper's input file name)". Click **Continue**. **Skip** goes on without a file; you then pick the chain yourself (Skip is only offered at the start, not when you change the file later).
   - **Which chain are you working on?** (see section 3).
   - **What are you doing today?** **Upload issues** shows only the Upload and Mobile App tabs (Mobile App is for Choice only). **QA + fixes** shows only the QA and QA Fixes tabs, with the QA dashboard chain set to the chain found.
   The app asks all of this at every start. The button in the top corner, **Upload issues · change** or **QA + fixes · change**, switches between the two.
6. Closing the tool window stops the app. So does **Quit app** in the top corner, after it asks you to confirm.

At start the Terminal window says "Checking for a newer version of MP Assistance (this is 1.12)..." and then "This is the latest version." or the update lines (see Installing and updating). When the app starts it first closes any tool Chrome left open from an earlier run, so the windows open cleanly. When it stops it closes the tool's Chrome too, unless the other copy of the app (the testing copy) is using it.

The header shows the version number next to the app's name. **Light mode / Dark mode** switches the theme.

**Folding sections:** click any section heading (or press Enter on it) to fold it up, and again to open it. The app remembers your choices. **1. Chrome**
and the **Log** boxes start folded, since they are rarely needed. The Chrome heading still shows "· running" or "· not running", so you can see
its state without opening it.

[Back to contents](#mp-assistance-how-to)

## 3. Choosing the chain and the daily limits

After you have chosen the results file, a popup asks **which chain you are working on**: Choice, Best Western or Wyndham.

- **How the chain is found.** The popup starts on the chain the app found from your results file, and says "Matches the results file", or warns "The results file looks like Wyndham…, not Choice" if you pick another one. The app works the chain out from the scraper's run log
  next to the file (its input file name, such as "Wyndham Mobile Web Parity 23-11-2026.csv", or its brand chain), from the brand.com site in the file, or from the brand codes and hotel names (Choice codes have letters, like `txm32`; Wyndham and Best Western codes are numbers,
  told apart by "by Wyndham" or "Best Western" in the hotel names). If the file is for another chain than the one chosen, the app switches and says so (when you change the file), or warns (when you picked the chain by hand). If it cannot tell, it says so.
- **Standard limits.** The popup shows the chosen chain's standard daily limits in one line. For Choice it reads "Standard daily limits: 38 in all: Booking.com 17 (16 web + 1 Mobile App), Expedia 17 (16 web + 1 Mobile App), Priceline 4". Wyndham is 50 and Best Western 10, with no per-channel limits. Under it the popup shows how many issues are confirmed today and how many are left.
  **Set custom limits** (next to **Continue**) opens the number boxes: **Web daily limit**, **Mobile App limit** and one per channel (0 = no limit for that channel). Custom limits last until the app is closed; every start is on the standard limits again. **Use standard limits** goes back.
- The button in the top corner has two parts: the chain name (`Choice ▾`) reopens the popup, and the count (`34/38 ↗`) opens
  today's dashboard in Parity Manager. The count comes from the dashboard, so it includes everyone's issues.
- Each chain has a **web limit for each of Priceline, Booking.com and Expedia** (Choice: 4 Priceline, 16 Booking.com and 16 Expedia web issues; Best Western and Wyndham have none). A channel that is full takes no more issues in a run: the rows past its limit are skipped without asking and listed in `left_out_<results name>.csv` (see section 4),
  and **Save issue** refuses one for it. The limit line under the header shows each channel's count, for example `Priceline 3/4`.
- Saving is refused once a limit is used up; **Save issue** checks the dashboard first and is what enforces the limits. A run loads **every remaining row** of the results file, so after declining one you can carry on down it.
  Once a channel's limit is used up, its remaining rows are left out of that run (not declined) and listed in `left_out_<results name>.csv`.
- **Ignore limits** (top corner, off at every start): switches the limit checks off for a demo or an exception. A red banner shows
  while it is on. One issue per channel per subscription still applies, and it creates **real** issues.
- The **Mobile App** tab only appears for Choice.

[Back to contents](#mp-assistance-how-to)

## 4. Upload tab: raising web issues

When you choose **Upload issues**, the app opens on this tab.

1. **1. Chrome:** the heading says "· running" when the tool's Chrome is open. If it says "not running", open the section and click
   **Open Chrome for the tool**.
2. **2. Results CSV:** this shows the file you chose at the start, and the app uses that one file for the whole session (the Mobile App tab uses it too). To use another file, click **Change file…**: it goes back through the file and chain steps.
   The app also remembers the file, so a page reload does not empty it.
3. Optional: tick **Dry run (preview only)** to see what would be processed without touching Parity Manager, or set **Limit rows** (left empty, it loads all the remaining rows).
4. Click **Start**. (To work only on the extra issues, see **Start with extra issues only** below.) The page scrolls down smoothly to the **3. Run** card, and scrolls there once more when the first issue appears. For each eligible row the tool fills the Parity Manager form in Chrome and
   shows a **card** there with:
   - the values as the form holds them (rates, currencies, cancellations, channel, platform, files attached), each with a ✓ or ✗ against what was meant. **Base currency** and **Channel currency** come after the channel rate,
     with a ✓ when they match the currency in the issue link;
   - **Base platform**: when the tool fills the form it sets this by chain (Choice and Best Western: Desktop, Wyndham: Mobile Web); a chain with no rule is left as the issue link pre-filled it. The row shows what the form holds, with a ✓ or ✗ against the chain's value.
     While the issue is ready, the row has a list (Desktop, Mobile Web, Mobile App) to change it on the form yourself. A change is noted in the done file as "Changed by hand: base platform";
   - both screenshots.

   If the results file had a cancellation wrong, click **Untick** or **Tick** beside that row on the card. It changes the form in Chrome straight away.
   The done file notes "Changed by hand" for it.
5. Check the card, then click one of:
   - **Save issue**: clicks Parity Manager's Save. The tool first re-checks the dashboard and refuses, with a reason, if the save would
     go over the limit or double up an existing issue.
   - **Decline**: use it for an issue that should not be raised, for example one that cannot be confirmed. Declining an issue frees its place, so the next row of that channel is shown. Type a reason in the box next to it
     first if you like. The issue is recorded in the done file as `declined` with your note, and it **does not come back**: not in later runs,
     not on the Mobile App tab and not in QA.
   - **Skip**: leaves the issue for now. It is not recorded as declined, so it can come back in a later run. It frees that channel's place, so the next row of that channel is shown.
   - **Stop run**: stops after leaving the current issue unsaved.
   If a run ends straight away, the card says why, for example "Nothing to upload: no issue in this file can be filled" with the counts, or the last lines of an error. A preview (dry run) says "Preview finished…" and points to the Log.
   A wrong base platform reads like "Mobile Web · should be Desktop" in red. The **Base platform** and **Channel platform** rows sit together under **Channel**. The screenshots on the card always belong to that issue.
   To look back at earlier issues of the run, use **Earlier** and **Later** in the card's header. You see each issue read-only: its values, the ✓ and ✗ marks, both screenshots, and how it ended (Saved, Skipped, Declined or Moved on).
   **Save issue**, **Skip**, **Decline** and the change controls are off while you look back, and **Back to current** returns to the issue being filled. The run keeps going meanwhile and the card does not jump forward. The history clears when the run ends.
6. When you are done, click **Upload issues · change** in the top corner and choose **QA + fixes** to check what was saved (see section 6). The QA tabs are not shown while you upload.

Which rows are processed: `status` and `branddotcom_status` both `ok`, and the channel rate lower than brand. Rows are skipped if that
hotel and channel already have an issue today (on the dashboard, saved here, or earlier in the file). The **Log** at the bottom
says how many rows were skipped and why, for example "not lower than brand" or "already on the dashboard". When the run ends it prints a summary
of how many issues were saved and declined. Each new issue's screenshots start at the top.

**Rows past a channel's limit are left out for you.** A run does not show rows once their channel is full, so you never have to Decline them. For example, with 18 Expedia rows and a limit of 16, the 17th and 18th Expedia rows
are never shown. These rows are not written to the done file, so they stay available on the Mobile App tab (a Decline, by contrast, is recorded and never comes back). When the run ends the Log says how many rows were left out, that they are still available for Mobile App, and the name of the file that lists them.
That file is `left_out_<results name>.csv`, saved next to the results file. It has one line for every row that was left out, with the time, the channel, the brand code, the arrival date, the subscription id, the hotel name, the client and the reason
(for example that the channel was full for today). It is not a done file, so it does not stop those rows coming back on the Mobile App tab.

**Start with extra issues only** (next to **Start**) loads only the rows past each channel's limit, for example the 17th and later Expedia rows when the Expedia limit is 16, and leaves out the rows within the limit.
**Save issue** still checks the dashboard first, so a limit is still enforced when you save.

**Export extra issues** (next to it) saves a zip called `extra_issues_<results name>.zip`. It holds a results CSV with only the rows past each channel's limit
(rows already saved or declined in the done file are left out), marked with `extra_issue` = `yes` in a column of its own, and the screenshots those rows use, all in one flat folder.
The zip downloads in your browser and a copy is also saved next to the results file; the message under the Start row says where, and errors show there in red. If no rows are past a limit, it says there is nothing to export.
To check the extras somewhere else, for example on another computer or by someone else: choose the zip (or the unzipped CSV) at the start or with **Change file…**, then click **Start with extra issues only** on the Upload tab.
It loads exactly the marked rows, and finds the screenshots by file name next to the CSV. Exporting from an extras file again exports its marked rows and keeps the file name.

**Problems with the results file.** When you choose a results file or zip at the start (or with **Change file…**), the app checks it. If it has anything to report, a popup opens at the file step. Its heading says whether the run can go ahead:
**The run can go ahead**, or, in red, **This file can't be uploaded** when no issue in it can be uploaded. Under the file name it gives the count, for example "45 of 46 issues can be uploaded; 1 is left out (listed below)." or "All 46 issues can be uploaded. The notes below do not affect the run."
After you close it, the line under the file name on the Upload tab says the same in short, for example "45 of 46 issues can be uploaded; 1 is left out.", with a **Details** link that opens the popup again.
The check looks only at rows that would be issues (scraped OK and lower than brand). Each section lists the hotels as hotel [code] · channel, with the scraper's reason where it gave one:
- **No brand.com screenshots:** none of the issues has brand.com data, so the run cannot go ahead. This usually means the scraper was run with no brand chain selected (the popup says so when the scraper's run log next to the file shows it). Run the scraper again with the chain chosen.
- **Brand.com page not read (X of Y issues):** the scraper could not read brand.com for these, so they have no base screenshot and are left out of the run. The other issues are not affected.
- **Brand.com screenshot files not found** and **Channel screenshot files not found:** the file names an image that is not next to it. These issues are left out of the run.
- **No cancellation columns** (a note; the run is not affected): the cancellations are left as each issue link pre-fills them, so check them on every issue.
- **Rows the scraper could not read (N)** (a note; the run is not affected): the channel page could not be read for these rows, so they are not issues.

Rows the scraper skipped because a channel's limit was reached are not listed, since they are not errors.

Each tab shows only its own kind of run: a web run shows on the Upload tab and a Mobile App run on the Mobile App tab.

**Default runs folder:** under *2. Results CSV*, click **Set default runs folder…** and pick the folder that holds your run folders (for example
`parity_scraper_screenshots`). At the start, **Load latest results** takes the newest `results_….csv` in it, chosen by the time in the file name, and when a default runs folder is set that newest file is already filled in. **Choose file…** at the start still lets you pick any CSV.
The file step also accepts a **zip** that holds a results CSV and its screenshots, such as the scraper's zip of the run, the zip made by **Export extra issues** or a zipped run folder (the same goes for adding a results file on QA Fixes).
The app unpacks it into a folder next to the zip, named after the zip, and loads the CSV inside; choosing the same zip again reuses the unpacked files. A zip with no results CSV, or with more than one, gives an error message.
So an extras zip can be used for web issues and for Mobile App issues without unzipping it by hand. The QA done-file pickers do not take zips. If macOS says the app cannot look inside
the folder, open System Settings > Privacy & Security > Files and Folders (or Full Disk Access), switch it on for Terminal, and start the app again.

[Back to contents](#mp-assistance-how-to)

## 5. Mobile App tab: raising app issues from phone screenshots

Choice only. Booking.com and Expedia only, limit one of each per day.

1. **1. Results CSV:** this always shows the file chosen at the start, the same as the Upload tab. Change it there with **Change file…**.
2. **2. Issues** lists the rows that are lower than brand and have no issue yet today for that hotel on that channel.
   - The **Left out** line counts the rows that were not listed and why.
   - ⚠ next to a hotel means its base screenshot file was not found next to the results file.
   - A note appears if a `done_…csv` next to the results file already holds saved issues (rows saved there are skipped).
3. For each row, on your phone:
   1. Click **QR / link**. A popup shows the Expedia or Booking.com page (the one the Lighthouse link redirects to) as a **QR code**.
      Scan it with the phone, or use **Open page** to open it on the computer, or **Copy link**.
   2. Take the phone screenshot of the page.
4. Back in the app, for each row:
   - **Choose phone screenshot…**: (the button then shows the file name with ✓) pick the JPEG or PNG (AirDrop works; choose *Options > Most Compatible* so iPhone photos are JPEG, not HEIC).
     A copy is saved with a `.png` name in a `mobile_app` folder next to the results file; your original is untouched.
   - Type the **App rate** shown on the phone screenshot.
   - Choose the **Channel cancellation** shown on the phone page (**Ticked** for refundable, **Not ticked** for non-refundable). It can differ from the
     web page, so it is never copied from the results file for a Mobile App issue.
   - The row shows ✓ once it has all three. The button at the bottom then reads **Upload 3 ready issues** (the number of rows that are ready).
5. Optional: **Send screenshots to Drive** puts the phone screenshots you have chosen into today's folder in the Choice Mobile APP screenshots folder on Google Drive
   (year, month and day folders are made if they are missing). It uses the Google sign-in of the tool's Chrome and needs the tool's Chrome to be running. The message beside the button
   says how many were sent, and links to the folder.
6. Optional: **Check all links** follows every row's link and marks each QR button ✓ or ✗ (hover a ✗ for the reason) before you head to your phone.
7. Click **Upload ready issues**. The forms are filled with Channel platform set to Mobile App, and the card, **Save issue**, **Decline**, **Skip**
   and Log work exactly as on the Upload tab, including the smooth scroll to the Run card and the **Tick / Untick** switch for cancellations.
   The table keeps your cursor and anything you have typed while the page refreshes in the background. When the file changes, the tab glides
   to the **2. Issues** list.

[Back to contents](#mp-assistance-how-to)

## 6. QA tab: checking what was saved

The QA tab checks that the values on the issues themselves match the Lighthouse screenshots. You confirm each one.

1. Choose **QA + fixes** at the start (or with the button in the top corner). The **QA** tab opens and loads **today's confirmed issues for the chain** from the dashboard by itself. (**Load from dashboard**
   reloads the list.) To check one run's issues instead, click **Choose done file…** and pick its `done_….csv` (one sent to you by someone else works too), or **Use Upload tab file** for the results file chosen at the start.
   Each file loaded here starts a fresh QA: marks from an earlier QA of it are set aside, renamed with a timestamp.
   The **Dashboard chain** list next to that button picks which chain to read from the dashboard. It does not change the chain used on the Upload tab. In **QA + fixes** mode it starts on the chain found from your results file (if you skipped the file, pick a chain yourself); choosing a QA file reads the chain from it, and you can also pick a chain and load straight from the dashboard without a QA file. Picking a chain does not load by itself: click **Load from dashboard**.
2. Optional: if a colleague has already QAed some of them, click **Skip issues in a QA cache…** and choose their `qa-cache_….csv`
   (you can add several) or their `COMPLETED_qa_….csv`. Issues they marked **Looks right** are left out; ones marked **Problem** stay in. A line shows how many were skipped.
   To look at only some issues, click **Only these issues…** and choose a QA file: the tab then lists just the issues in it. Use this to recheck the Problems you exported from the QA Fixes tab.
3. Step through the issues with **‹** and **›**; the page glides smoothly to the top of each issue's card. For each one:
   - The table lists the issue's own values, read from Parity Manager in the background: subscription id, arrival date, channel, platform,
     base and channel rate, both cancellations, **Base platform**, **Base currency** and **Channel currency**. The currencies (for example USD or CAD) are only shown, to check against the screenshots; they are not compared with anything.
     **Base platform** is checked by chain, because Parity Manager accepts any value: Choice and Best Western should have **Desktop**, Wyndham should have **Mobile Web**. A wrong value is crossed, for example "✗ should be Desktop", and the message under the table says so.
     For issues loaded from the dashboard the table has a third column that shows this mark. An issue with no chain recorded is not judged.
   - The Lighthouse **screenshots** (Brand.com and the channel) load beside it. Check the values against them. Click the brand code to copy it.
   - **Open issue + Geoinsight** opens the issue and its Geoinsight page in the tool's Chrome if you want to look closer.
4. Mark each issue **Looks right** or **Problem**, with an optional note.
5. **Your QA cache:** every mark is also saved in `qa-cache_dashboard_<chain>_<date>.csv` (in the `qa_from_dashboard` folder), or in `qa-cache_<name>.csv` next to the done file when you loaded one. It holds
   your computer's username, the time, the issue and your result and note, and is updated with every mark. **Download my QA cache** gives
   you a copy to look at or to hand to the next person.
6. When every issue is marked, the page glides down to the QA report and **Download QA report** unlocks. The results file is kept as `qa_<name>.csv` while issues remain (unmarked ones
   show "Pending") and becomes `COMPLETED_qa_<name>.csv` when finished.

If you restart the app during QA, the tab loads the list again. Your marks are kept in the cache file; choose it under **Skip issues in a QA cache…** to leave those out.

[Back to contents](#mp-assistance-how-to)

### QA Fixes tab: correcting issues marked Problem

Use the **QA Fixes** tab for issues you marked **Problem**. It changes the real issue in Parity Manager, so check before you apply.

1. **1. The Problem issues:** click **Choose a QA file…** and pick a `qa-cache_….csv` or a `COMPLETED_qa_….csv`, or click **Use today's QA** for today's QA of the chain shown on the QA tab. The Problems are listed below. If you want to retake a screenshot,
   also click **Add a results file…**: the day's results file holds the brand and channel page links, and an extra issues file or zip can be added too. Each file you choose is added to a list, and the app looks for an issue's links in each file in turn.
   **Clear** empties the list of QA files and the list of results files.
2. Pick an issue from the list. **2. Fix the issue** shows its current values and the two Lighthouse screenshots.
3. Change what is wrong, leaving the rest as it is:
   - **Base shop rate** or **Channel shop rate**: type the right number.
   - **Base cancellation** or **Channel cancellation**: choose **Ticked** or **Not ticked**.
   - **Base platform** or **Channel platform**: choose Desktop, Mobile Web or Mobile App. The **Now on the issue** column shows the platform the issue really has, and adds a red "✗ should be Desktop" (or Mobile Web) when the base platform is wrong for the chain.
   - **Screenshots**: click **Choose a new image…** under either screenshot to replace it.
4. **Open brand page**, **Open channel page** and **Open Geoinsight page** open those pages in your everyday Chrome, so you can look closer or take a new screenshot. A note on the fix is optional. In the header of **2. Fix the issue** (the line with the hotel, channel and issue number), the issue number is an underlined link: click it to open that issue's page in Parity Manager in your everyday Chrome, the same way as the buttons above. Hovering over it shows where it goes.
5. Click **Apply the changes** (it shows how many changes). The app asks you to confirm, then saves to the real issue. The fixed issue goes back to unchecked on the QA tab and is removed from your QA cache, so it cannot be skipped by mistake.
6. **Export fixed Problems** saves `qa-problems_<chain>_<date>.csv` with the issues you fixed (tick **include the ones not fixed yet** to put every Problem in it). It is also saved by itself when the last Problem is fixed.
   On the QA tab, load it with **Only these issues…** to check the fixes.

[Back to contents](#mp-assistance-how-to)

## 7. Good to know

- **One issue per channel per subscription.** Parity Manager takes only one for a hotel on a channel. The same hotel on a different channel is fine.
- **The dashboard is the record** of what is confirmed. If it cannot be read, the tool falls back to its own note of what this computer saved today
  and says so.
- **Messages and questions** appear in a box inside the page, with **OK** / **Cancel** and, where it helps, a clear action button such as **Ignore limits**. They no longer appear as browser pop-ups.
- **Screenshot viewer:** click any screenshot to open it large. The viewer remembers the zoom separately for the brand.com screenshot and the channel screenshot, as a percentage of each image's own size, and carries it over to the next issue,
  to closing and reopening the viewer, and to restarting the app. The percentage in the viewer's toolbar shows the current zoom, for example "70%", or "38% (fit)" while the whole screenshot is fitted to the window. Choosing **Fit** makes that kind of screenshot open fitted again.
  It also remembers how far down you scrolled, per kind of screenshot (brand.com, channel), along with the zoom.
- **While a run is going,** the buttons that change how it works are greyed out until it finishes: **Ignore limits**, the chain button, the **Upload issues / QA + fixes** button, **Change file…** and the other buttons that choose a file or folder,
  **Dry run** and **Limit rows**, **Start** and **Start with extra issues only**, **Check all links**, the QA tab's load and choose buttons and **Dashboard chain**, and **Apply the changes** on QA Fixes.
  **Stop**, **Save issue**, **Skip**, **Decline**, the **Tick / Untick** buttons, **Export extra issues**, the tabs and **Quit app** stay available. The status line reads "Running… (settings and file choices are locked until it finishes)".
- **File windows open one at a time.** When you click a button that opens a Finder window (such as **Choose file…**), the buttons that can open one are switched off until it is done, and a second click is ignored. If you do not see the window,
  check Finder or press Cmd + Tab, then finish or cancel it.
- **Nothing is deleted.** Skipped and saved rows are recorded in `done_<name>.csv`; a re-run skips rows already saved.
- **Updating:** the app checks for a newer version every time it opens; see [Installing and updating](#installing-and-updating) below.
  The QR codes need the `segno` package, which `start.command` installs by itself if it is missing.

[Back to contents](#mp-assistance-how-to)

### Installing and updating

**First install:** see [Installing MP Assistance](#installing-mp-assistance-first-time) at the top.

**Updating:** every time the app opens it first asks GitHub whether there is a newer version, installs it, and then starts, so you normally do nothing. (This needs version 1.8 or newer; an older install is offered the update on the screen below instead, once it is open.) If a newer version came out while the app was left open, a screen offers it when the page loads:

1. A screen in front of the page says **Version X is available**, with what changed. Click **Update now** (or **Later**).
2. The app downloads and checks the new version. Your settings, the daily record, QA files and sign-in are kept, and the files it replaces are copied to
   `.update_backup` first. It will not update while a run is in progress.
3. When it says the version is installed, close the tool window and open the app again.
4. When the app opens on the new version it shows **Updated to vX** with what changed. Click **Got it**.

At start-up the update happens before the app opens, and Terminal prints "Checking for a newer version of MP Assistance (this is …)..." followed by "Updating MP Assistance … -> …"; the **Updated to vX** screen then appears as soon as the app opens. If there is no newer version, Terminal says "This is the latest version." and the app works as usual.

**For whoever publishes versions:** the app's folder is `hendrikusprinsloo-ux/mp-assistance` on GitHub (public).
1. Raise `VERSION`, then run `./package.sh`. It writes `MP-Assistance-v<version>.zip`, a copy named `MP-Assistance.zip`, and a `.sha256` file, next to the app's folder (not inside it).
   Your settings, daily record, sign-in, QA files and `docs/archive` are left out of the zip.
2. On GitHub, create a **release** tagged `v<version>` (the same number as `VERSION`) and write the changes in its description: that is the text people see after updating. Publish it as the latest release, not as a draft or pre-release, or the install line and the update check will not see it.
3. Attach all three files. Without the checksum an update is refused.
4. Keep write access to the repository to yourself and use two-factor sign-in, because whoever can publish a release changes the app on every computer that updates.

[Back to contents](#mp-assistance-how-to)

### If the Mac will not open the app

A new copy of the app (from a zip, AirDrop or a download) can be blocked with a message such as "cannot be opened", "is damaged" or
"cannot be verified", or it does nothing when double-clicked. macOS marks downloaded files as quarantined. Remove the mark:

1. Put the unzipped **MP Upload tool** folder where you want to keep it (for example in Documents).
2. Open **Terminal** (Applications > Utilities).
3. Type `xattr -dr com.apple.quarantine ` (with a space at the end), then **drag the folder into the Terminal window** so its path is filled in, and press Return:

```
xattr -dr com.apple.quarantine "/Users/<you>/Documents/MP Upload tool"
```

   `-d` deletes the quarantine attribute and `-r` does it for everything inside the folder. Nothing is printed when it works.
4. Open **MP Assistance.app** again. If it still will not run, give the launcher permission to run, the same way:

```
chmod +x "/Users/<you>/Documents/MP Upload tool/start.command"
```

If macOS still blocks it, open **System Settings > Privacy & Security** and click **Open Anyway** next to the app's name.

[Back to contents](#mp-assistance-how-to)

## 8. If something goes wrong

| What you see | What to try |
| --- | --- |
| Stuck on **Running…** and nothing appears in Chrome | Look at the tool's Chrome window: is it on the sign-in page or an error page? Sign in, or click **Stop** and start again. The **Log** at the bottom of the tab (it starts folded; click its heading) shows what the tool is doing. |
| A row you expected is missing | Read the **Left out** line (Mobile App tab) or open the **Log** (Upload tab). Common reasons: not lower than brand, already on the dashboard, already saved today, declined earlier. |
| ⚠ next to a hotel | The base screenshot is not in the same folder as the results CSV. Put the CSV and its screenshots together. |
| **Save issue** is refused | The message says why: over the limit, the subscription already has an issue on that channel, or the Mobile App slot for the day is taken. |
| QR popup says it could not reach the link | Click **Check all links** to see which rows fail. A page that is down or has changed its link is the usual reason. |
| QR popup says the QR package is missing | Restart the app so `start.command` can install it, or run `.venv/bin/pip install segno`. |
| The dashboard count looks wrong or is marked as this computer's count | The tool could not read the dashboard. Make sure you are signed in to Parity Manager in the tool's Chrome. |
| The Mac says the app cannot be opened, is damaged, or nothing happens | See [If the Mac will not open the app](#if-the-mac-will-not-open-the-app): run `xattr -dr com.apple.quarantine` on the folder. |
| The sign-in screen says Chrome is signed in as a non-Lighthouse address, or not signed in to a Google account | Click the profile icon in the top-right corner of the Parity Manager window, sign in with your **Lighthouse Google account** (or switch to it), then click **Check again** on the sign-in screen. Without it, Lighthouse pages such as the Geoinsight screenshots may not open. |
| "A file window is already open" or **Waiting for the file window…** stays on screen | Look for the window in Finder (or press Cmd + Tab) and finish or cancel it. It can take a few seconds to appear. |
| An update does not seem to apply | Quit the app (close the tool window) and open it again. |

[Back to contents](#mp-assistance-how-to)
