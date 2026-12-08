# Eastchester Irish Club app

- `index.html`: the phone app (Learn, Flashcards, Quiz, "Say it" pronunciation key)
- `game.html`: the desktop game show for meetings (open it on the laptop connected to the projector)
- `words.js`: the 208-word master reference that both pages use. `words.json` has the same data in a readable form.
- `manifest.webmanifest`, `sw.js`, `icons/`: what makes "Add to Home Screen" show the club icon and lets the app work offline

## Put it online with GitHub Pages (one time, about 10–15 minutes)

1. Sign in to github.com and click **New repository**. Name it something like `irish-club`. Choose **Public**, because the free GitHub plan only offers Pages on public repositories. Click **Create repository**.
2. On the new repository page, click **uploading an existing file**, or use **Add file › Upload files**.
3. Unzip this folder on your computer. Drag **everything inside it** into the upload box: the files, plus the `icons` folder. Don't drag the outer folder itself. Click **Commit changes**.
4. Open the repository's **Settings** tab, then click **Pages** in the left sidebar (under "Code and automation").
5. Under **Build and deployment › Source**, choose **Deploy from a branch**. Set the branch to **main** and the folder to **/(root)**, then click **Save**.
6. Wait a minute or two, then refresh the page. GitHub shows the site address, which looks like `https://YOUR-USERNAME.github.io/irish-club/`.

- Phone app: `https://YOUR-USERNAME.github.io/irish-club/`
- Game show: `https://YOUR-USERNAME.github.io/irish-club/game.html`

## Put the icon on a phone

- **iPhone:** open the link in **Safari**, tap **Share**, then tap **Add to Home Screen**.
- **Android:** open the link in **Chrome**, tap the **⋮** menu, then tap **Add to Home screen** or **Install app**.

After the first visit the app works without signal. Only the "Hear it" recordings need the internet.

## Making changes later

If you replace `words.js` or a page, open `sw.js` and change `eic-v1` to `eic-v2` (then `eic-v3`, and so on). That tells the phones to pick up the new version.
