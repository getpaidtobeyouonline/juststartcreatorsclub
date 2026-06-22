# Just Start Creators Club — The App Vault 💛

> **Just Start. Perfect Not Required.**

A complete, beginner-friendly digital toolkit for **Just Start Creators Club**, a faith-led Skool community for women creators founded by Lillie Pinckney. This repo contains **100 self-contained HTML mini web apps**, a branded vault homepage, a design-system reference, and all the **Skool classroom lessons**.

Everything here is built to be **portable, offline-friendly, and resellable**. No build step, no frameworks, no API keys, no backend.

---

## 📦 What's inside

```
just-start-creators-club/
├── index.html                  # The App Vault homepage — links all 100 apps, grouped by theme, with live search
├── design-system.html          # Colors, fonts, buttons & cards reference
├── README.md                   # You are here
├── <100 app files>.html        # All 100 mini apps, flat in the root (e.g. just-start-daily-action.html)
└── skool-modules/              # 45 Markdown lessons across 9 modules — paste straight into Skool
    ├── 01-start-here/
    ├── 02-just-start-roadmap/
    ├── 03-ai-made-simple/
    ├── 04-create-it/
    ├── 05-sell-it/
    ├── 06-show-it/
    ├── 07-creators-toolkit/
    ├── 08-mindset-faith-confidence/
    └── 09-take-action/
```

All 100 apps, plus `index.html` and `design-system.html`, sit **flat in the root** so you can upload them straight to GitHub Pages — no nested folders to worry about. The vault homepage still groups them into 10 themes visually. (The `skool-modules/` lessons are for pasting into Skool, not for web hosting — you don't need to upload them to Pages.)

Each app is a **single `.html` file** with all CSS and JavaScript inline. The only external resource is the Google Fonts CDN. Anything members save (trackers, planners, checklists) is stored in their own browser via `localStorage`.

---

## 🚀 How to host it free on GitHub Pages

1. Create a new GitHub repository (e.g. `just-start-creators-club`).
2. Upload this whole folder (or `git push` it) to the repo's **main** branch.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** branch and the **/(root)** folder, then **Save**.
5. Wait a minute. Your vault goes live at:
   `https://YOUR-USERNAME.github.io/just-start-creators-club/`

The homepage is `index.html`, so that URL opens the App Vault automatically. Every app is reachable from there.

> **Tip:** You can also host any *single* app on its own — just upload that one `.html` file. That's what makes them easy to resell individually.

---

## 🔗 How to swap in your real link

Every app and the homepage use a placeholder **"Join the Club"** link: `href="#"`. Replace it with your real Skool or Beacons URL in one pass.

**On Mac/Linux**, from inside the project folder:

```bash
# Preview which files contain the placeholder first
grep -rl 'href="#"' . --include="*.html"

# Replace href="#" with your real URL across every HTML file
# (swap in your actual link)
LINK="https://www.skool.com/your-community"
grep -rl 'href="#"' . --include="*.html" | while read f; do
  sed -i '' "s|href=\"#\"|href=\"$LINK\"|g" "$f"   # macOS
done
```

On Linux, use `sed -i` (without the `''`). On Windows, use VS Code's **Search → Replace in Files**: find `href="#"`, replace with your URL, across `*.html`.

> Want to be precise? The placeholder always sits next to the text **"Join the Club"** in the footer, so you can also find-and-replace by hand quickly.

---

## 🎨 The brand system

Open `brand/design-system.html` in any browser to see the full palette, fonts, and components. Quick reference:

| Token | Hex | Use |
|------|------|-----|
| Blush Pink | `#E3A9A1` | Primary |
| Soft Blush | `#F4DAD6` | Light backgrounds |
| Cream White | `#FBF6EF` | Page background |
| Soft Mint | `#B9DDC9` | Success / accent |
| Lilac | `#CDB9DE` | Secondary accent |
| Taupe | `#BCA890` | Neutral / borders |
| Gold | `#C9A53D` | Buttons / highlights |
| Soft Charcoal | `#403B38` | Text |

**Fonts (Google Fonts):** Playfair Display (headings), Lora (serif body), Quicksand (UI & body).

To rebrand for resale, edit the `:root { ... }` CSS variables and the wordmark text near the top of any app — every color flows from those variables.

---

## 💸 White-label resale notes

Because each app is **one self-contained file**, members (or Lillie) can sell them in flexible ways:

- **Single apps** — sell one tool as a low-cost product or tripwire.
- **Themed bundles** — e.g. "The AI Starter Pack" (the 10 AI apps) or "The Pricing Toolkit."
- **The full vault** — all 100 apps as a premium bundle.

**To white-label an app for a buyer or your own brand:**

1. Open the `.html` file.
2. Change the **wordmark** ("Just Start Creators Club") in the header.
3. Update the `:root` color variables to the new brand palette (optional).
4. Swap the footer **"Join the Club"** link for the new owner's URL.
5. Save and host. That's it — no build tools needed.

> Keep the apps as single files when you distribute them. That portability *is* the product.

---

## 🎓 The Skool classroom (45 lessons)

`skool-modules/` holds every lesson as a Markdown file, ready to **copy-paste straight into Skool**. Each lesson follows the same format:

- A **Quick win** line (what they'll walk away with)
- **The lesson** (taught in Lillie's warm "big sister / Craft Diva" voice)
- **Your action step 💛** (one small, doable task)
- **🛠️ Use this from the App Vault** (which apps help, and how)

**The 9 modules:**

1. **Start Here** — welcome, guidelines, the Just Start mindset, meet Lillie
2. **The Just Start Roadmap** — your 30-day path to a first sale
3. **AI Made Simple** — AI explained for nervous beginners
4. **Create It** — products, Canva, craft-to-clicks, print-on-demand
5. **Sell It** — pricing, offers, simple funnels, the first sale
6. **Show It** — content without overwhelm, captions, no-camera promotion
7. **The Creators Toolkit** — how to use & resell the App Vault
8. **Mindset, Faith & Confidence** — the inner game of just starting
9. **Take Action** — sprints, accountability, and the Wins Wall

---

## ✅ Technical notes

- **No backend, no API keys, no paid services.** Every "AI" or "generator" app either uses a smart built-in content library *or* outputs a ready-to-paste prompt you can take to ChatGPT or Claude (with a one-tap copy button).
- **Mobile-first & responsive** — built for phones, with large tap targets.
- **Saved data is local** to each visitor's browser (`localStorage`), with reset/clear options. Nothing is uploaded anywhere.
- **Works offline** once loaded (except the Google Fonts, which need a connection on first load).

---

Built with 💛 for women who are ready to **just start**.
