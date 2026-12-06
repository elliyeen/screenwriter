# What's new

Plain-language notes on what you can do now. For every technical detail see [CHANGELOG.md](../CHANGELOG.md). Production (https://write.elliyeen.com) runs 0.21.6. **The source in this repository is an older public snapshot (0.6.3) and does not contain these features.** Everything below is live in the private beta unless it says beta, off by default, or not switched on.

## Write your first scene (0.21.6)
- Click the **?** beside the Element menu. At the bottom is **How to write your first scene**: six small steps, one question each. You can skip the two optional ones, go back, and close it and come back later.
- It is a practice box, **not your script**. Nothing is added to your script and nothing is sent anywhere. At the end, **Copy my scene** if you want to keep it.
- In the Story review beta, you can now say which scene a fact belongs to, and **Go to scene** takes you there.

## Story review, a quiet check you turn on yourself (0.21.5, beta)
- **Off until you turn it on.** Open **Options > Story review (beta)**. A **Story** tab appears (screenplays only).
- **You type the facts; it checks them.** Add facts such as "Ann's age is 30", "Bob learns the secret", "the party happens at minute 100", or "the drive home is at least 10 minutes after the party". It lists where two facts disagree, or says "not established" when it cannot tell. For each one you choose **It is on purpose**, **Dismiss** or **Confirm**, and you can reopen it.
- **It never touches your script.** It does not read your script, change it, give a score, or send anything anywhere. Facts and your choices stay in this browser, for each script. Guessing facts from your writing is not built.
- This is a beta: it is small on purpose. See docs/STORY-REVIEW.md for what it can and cannot do.

## A simpler home page (0.21.4)
- The home page no longer has the **Explore the editor** button. **Start writing now** and **Make a free account** are still there.

## What each screenplay element means (0.21.3)
- **A small ? beside the Element menu** (screenplays only) opens an optional guide to the six elements: Scene Heading, Action, Character, Parenthetical, Dialogue and Transition. For each one it says where or what it is, when to use it, when not to, an example, and what the Element menu does. It also shows one small scene with each part named, and marks the element your cursor is on. It never changes your script, never takes over your typing, and closes with the button, Close or Esc.

## Bold scene headings (0.21.2)
- **New screenplays start with bold scene headings** (INT., EXT., I/E.). Options > **Bold scene headings** is now a choice for each project: switch it off for a plain traditional look. Scripts you already have print the way they did before. Bold shows on the page preview, PDF, print and Word. Your text, margins and page count do not change. The writing box stays plain text. Final Draft applies its own heading style.

## Title page contact, Previous/Next tip, and a rename report (0.21.1)
- **Your mailing address on the title page.** Put your name, address and email in a **Contact:** block (one line each). It prints at the bottom left of the title page in the PDF, Word and Final Draft files. Final Draft files used to leave it out; now they include it (under the author, because Final Draft has no fixed bottom-left slot in this format).
- **A switch to leave it out.** Options > **Show contact details on the title page**. It is on to start, so scripts that already have a Contact block look the same. Turn it off and the address, phone and email are left out of the downloads; the copyright stays. A file you send cannot be taken back. Nothing is ever filled in from your account.
- **Previous tip / Next tip.** In the Check tab (with Writing tips on), step through every tip in order. It says where you are, for example "Tip 2 of 5".
- **After a rename, a short report.** It says how many other places still say the old name and where (action, dialogue, scene headings). They are left as they are on purpose. It only says "nothing else says it" when it read the whole script.

## Writing tips and a safer Rename (0.21.0)
- **Writing tips (off by default).** Open **Options** and turn on **Writing tips (grammar and punctuation)**. The **Check** tab then lists common slips next to spelling: a word twice in a row, "could of", a small "i", "a" or "an", a missing capital after a full stop in the action, two spaces, and comma spacing. Each tip says why, and offers the fix. Press the fix to change that one place (Ctrl+Z undoes it), **Ignore** to hide it, or **Stop this tip** to turn that kind off for the script. It only suggests; you decide. It runs in your browser, so your script is not sent anywhere. It does not promise perfect grammar.
- **Names, scene headings and notes are left alone.** In dialogue it is gentler, because people do not talk in perfect sentences.
- **Rename a character now changes the speaker names only.** If you rename LARRY to CHARLIE, the lines that say LARRY (and LARRY (V.O.)) change. What people say, the action, and full names like LARRY TOWER stay as they are, unless you tick that exact place in the list.
- Not ready yet: underlines in the text, UK English.

## Sharing you can see and control (0.20.0 to 0.20.4)
- **Send to read.** Press **Share**, choose **Send to read**, type an email address, press Send. The person gets an email, types a code we send to that same address, and reads a copy of your script as it was when you sent it. They cannot change it, and your later edits do not change it. Turn it off any time, or it ends on its own.
- **One simple Share window.** Three choices, one at a time: **Send to read**, **Write together**, **Get a link**. Extra settings (watermark, PDF, how long) are folded under **Options**. There is a **Cancel** button, and the Share button now sits at the top of the editor.
- **A watermark in your own words.** Type the text you want (for example CONFIDENTIAL or a name). It shows faint and large on every page the reader sees, and on the PDF if you allow one. A small example page shows how it will look as you type.
- **How they can reach you.** You can add a contact line. The reader sees it under the title and on the PDF.
- **See what happened.** A script you sent shows **Sent to 2 · 1 opened** on its Studio tile, and the Share window lists each person. "Opened" means they opened the copy; it does not prove they read it.
- **Invited to you.** If someone sends you a script, it appears in your Studio under **Invited to you**. You are asked once what you do (writer, producer, director, publisher, lawyer, other). You can pick more than one.

## Writing and pages
- **The Enter key now works on empty lines (0.20.2, 0.20.3).** Pressing Enter more than once adds empty lines that push your text down and can start a new page, in screenplays, books, research papers, podcast scripts and journals. One blank line still just separates paragraphs. A PDF never ends with blank pages. See [PAGINATION-KNOWN-ISSUES.md](PAGINATION-KNOWN-ISSUES.md) for what is and is not matched with other tools.
- **Progress on your tiles.** Each tile shows one segment per milestone (Outline, First Draft, Second Draft, Final Draft) with a short label, instead of a percentage ring.

## Your account
- **Name in three parts.** Settings > Account: first name, last name, and an optional pen name. Invitations say "by" your pen name if you set one.
- **Signing out ends every session.** There is one **Sign out** button, and it signs you out on every device.
- **Cleaner Settings and dialogs.** The values in Settings no longer break in the middle of a word, and the buttons at the bottom of dialogs are evenly spaced.

## Built, not switched on yet
These are finished and tested but off in production until the owner and counsel approve them: agreements to read and accept (sign-up, recipients, and a pop-up for existing accounts), writer profiles, and changing your email address inside the app. See [LEGAL.md](LEGAL.md).

## Earlier
0.19 added writing without an account at `/try`, a save line under the title that tells the truth, a safe merge when two tabs edit, and a one-click export of all your data. See [CHANGELOG.md](../CHANGELOG.md) for 0.19 and earlier.
