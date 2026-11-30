# Rose's Christmas Wishlist

A single-file wishlist (`index.html`) for family and friends. They can browse gifts, follow the shop links and claim a gift so nobody buys the same thing twice. Claims sync live through Firebase Realtime Database. Until Firebase is set up, claims are saved in the browser only.

## 1. Set up Firebase Realtime Database (about 2 minutes)

1. Go to <https://console.firebase.google.com>, click **Create a project**, give it a name (e.g. `rose-wishlist`), and turn Google Analytics off. It isn't needed.
2. In the left menu open **Build → Realtime Database → Create Database**. Pick a location (e.g. *Belgium (europe-west1)*), choose **Start in locked mode**, then click **Enable**.
3. Open the **Rules** tab, replace everything with the rules below, and click **Publish**:

   ```json
   {
     "rules": {
       ".read": false,
       ".write": false,
       "roseWishlist2026": {
         ".read": true,
         ".write": true,
         "claims": {
           "$item": {
             ".validate": "!newData.exists() || (newData.child('name').isString() && newData.child('name').val().length <= 60)"
           }
         }
       }
     }
   }
   ```

   These rules allow public read/write on the wishlist path only (`roseWishlist2026`, which matches `DB_PATH` in the config). If you change `DB_PATH`, change it here too.
4. Click the **⚙ gear → Project settings**. Under **Your apps**, click the **</>** (Web) icon and register an app (no Hosting needed). Firebase then shows a `firebaseConfig` snippet.
5. Open `index.html` and find the `CONFIG` block at the top of the `<script>`. Paste in your values. `apiKey` and `databaseURL` are the important ones:

   ```js
   const CONFIG = {
     firebase: {
       apiKey:      "AIza…",
       authDomain:  "rose-wishlist.firebaseapp.com",
       databaseURL: "https://rose-wishlist-default-rtdb.europe-west1.firebasedatabase.app",
       projectId:   "rose-wishlist",
       // storageBucket / messagingSenderId / appId can be pasted too, but aren't required
     },
     ORGANISER_PIN: "1225",   // change this!
     DB_PATH: "roseWishlist2026",
   };
   ```

   A Firebase web `apiKey` identifies your project. It isn't a secret password, so it's fine for it to be in a public page. Access is controlled by the rules above.
6. Open the page, tap **Organiser**, and enter the PIN. The bar should say **Live sync on**. Any claim you make should then show up on other phones within a second.

> Privacy note: with public read rules, someone technical could read the raw data (claimer names and notes) from the database. That's fine for a family list, but don't put anything sensitive in notes. The organiser PIN only stops casual peeking. It isn't real security.

## 2. Put it on GitHub Pages

The page needs a **public** repository. GitHub Pages on a free account only works for public repos. Don't use a private project repo.

### Option A: GitHub CLI (`gh`)

```bash
mkdir rose-wishlist && cd rose-wishlist
cp /path/to/index.html .
git init -b main
git add index.html
git commit -m "Rose's Christmas wishlist"
gh repo create rose-wishlist --public --source=. --push

# Turn on Pages (serves from the root of main)
gh api -X POST repos/{owner}/rose-wishlist/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

Replace `{owner}` with your GitHub username. After a minute or so the site is live at
`https://<your-username>.github.io/rose-wishlist/`.

### Option B: web upload

1. On github.com click **+ → New repository**, name it `rose-wishlist`, set it to **Public**, and click **Create**.
2. Click **uploading an existing file**, drag in `index.html`, and click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set *Source: Deploy from a branch*, *Branch: `main` / `(root)`*, and click **Save**.
4. Wait about a minute and refresh. The URL appears at the top of that page.

### Share it

Paste the `github.io` link into the family WhatsApp group. It opens in WhatsApp's in-app browser and works there. The page has `noindex` set, so search engines won't list it.

To update it later, edit `index.html` and push or upload it again. Claims stay safe in Firebase.
