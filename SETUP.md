# Homework Hub: putting it online + connecting Google & Microsoft

Homework Hub works fine as a file you open on your Chromebook. These steps are only for the
extra features that need a real web address:

- **Recent files** from your Google and Microsoft accounts
- **Chromebook pop-up reminders** (Chrome won't show notifications for a local file)

Budget about 30 minutes for all of it. Do the parts in order.

---

## Part 1: Put Homework Hub on GitHub Pages (free)

1. Make a free account at **github.com** (a personal email works best).
2. Click **+** (top right), then **New repository**.
   - Name: `homework-hub`
   - Leave it **Public**. Pages is free for public repos. People could see the app's code, but
     **not your assignments**. Those stay saved in your browser.
   - Click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` from this folder, then click **Commit changes**.
4. Go to **Settings**, then **Pages**. Under *Branch*, pick **main** and **/ (root)**, then click **Save**.
5. Wait about a minute and refresh. Your link appears at the top:
   `https://YOUR-USERNAME.github.io/homework-hub/`
   Bookmark it. This is your new Homework Hub.

### Move your existing assignments over
The new link starts empty, because each web address has its own saved data.
1. Open your **old** Homework Hub, then go to **Settings**, then **Export**.
2. Open the **new** link, then go to **Settings**, then **Import**, and pick that file.

### Updating later
When the app changes, upload the new `index.html` to the same repo (it replaces the old one).
Your data isn't touched.

---

## Part 2: Connect Google (recent Docs, Sheets, Slides)

Use your **personal** Google account for these setup steps. School accounts usually can't
create projects.

1. Go to **console.cloud.google.com** and accept the terms.
2. Top bar: open the project picker, then **New project**. Name it `Homework Hub`, then **Create**, then select it.
3. Search bar: **Google Drive API**, then **Enable**.
4. Left menu: **Google Auth Platform** (it may be under *APIs & Services*, then *OAuth consent screen*), then **Get started**.
   - App name: `Homework Hub`. Support email: yours.
   - Audience: **External**.
   - Contact email: yours, then **Create**.
5. **Audience**, then **Test users**, then **Add users**. Add every account you'll connect with
   (your school email and your personal one).
6. **Data Access**, then **Add or remove scopes**. Find and tick
   `.../auth/drive.metadata.readonly` ("See information about your Google Drive files"), then **Update**, then **Save**.
7. **Clients**, then **Create client**.
   - Application type: **Web application**
   - **Authorized JavaScript origins**: add `https://YOUR-USERNAME.github.io`
     (no `/homework-hub` at the end; Homework Hub's Settings page shows the exact text and you can click it to copy)
   - **Create**, then copy the **Client ID** (ends in `.apps.googleusercontent.com`).
8. In Homework Hub, go to **Settings**, then **Google Client ID**, and paste it. Then open **Recent files** and click **Connect**.

When you sign in you'll see **"Google hasn't verified this app."** That's normal for your own
test app. Click **Continue**.

**What Homework Hub can see:** only file names, types and dates. It can't open, change or delete
anything in your Drive.

### If your school account gets blocked
Google blocks new apps for school accounts of students under 18 unless the school's IT team
allows them. You'll see a message like "Access blocked" or "admin policy". Your options:
- Ask your school's IT team to allow the app (give them the Client ID).
- Connect your personal Google account instead.
- Skip it. Files you open *through* Homework Hub still show in Recent files.

---

## Part 3: Connect Microsoft (recent Word, Excel, PowerPoint)

1. Go to **entra.microsoft.com** (or **portal.azure.com**, then *Microsoft Entra ID*) and sign in.
   If it says you need a directory or subscription, you'll need a free Azure account first.
   That signup asks for a card to check your identity, so ask a parent to do that step.
2. **App registrations**, then **New registration**.
   - Name: `Homework Hub`
   - Supported account types: **Accounts in any organizational directory and personal Microsoft accounts**
   - Redirect URI: platform **Single-page application (SPA)**, URI
     `https://YOUR-USERNAME.github.io/homework-hub/`
     (it must match exactly; Homework Hub's Settings page shows it and you can click it to copy)
   - **Register**.
3. Copy the **Application (client) ID** from the Overview page.
4. *(Optional but tidy)* **API permissions**, then **Add a permission**, then **Microsoft Graph**, then **Delegated**.
   Add `Files.Read`, `Sites.Read.All` and `offline_access` (`User.Read` is already there).
5. In Homework Hub, go to **Settings**, then **Microsoft Client ID**, and paste it. Then open **Recent files** and click **Connect**.

Microsoft keeps you signed in for about a day. After that, click **Connect** again.

### If your school account gets blocked
You'll see "needs admin approval". Ask IT to approve the app, or connect a personal Microsoft account.

---

## Reminders
In **Settings**, then **Reminders**, click **Turn on** and allow notifications. You'll get a pop-up
the night before, the morning of, and an hour before anything with a due time. Homework Hub has
to be **open in a tab** (it can be in the background) for reminders to fire.
