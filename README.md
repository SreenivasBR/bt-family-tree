# 🌳 Bettadapura Thangli Family Tree

An interactive family tree web app connecting the Bettadapura and Thangli families across generations. Built with love for family — so everyone can explore, discover, and add to our shared roots.

🌐 **Live app:** [https://sea-turtle-app-cbs39.ondigitalocean.app](https://sea-turtle-app-cbs39.ondigitalocean.app)

---

## Features

- 🔎 **Explore view (default)** — search any name or nickname, see that person's details with parents and grandparents on one side and spouse, children, siblings and grandchildren on the other; click any relative to re-centre on them. Each person has a shareable link (`#p=<id>`) and the browser Back button retraces your steps
- 📊 **Full tree view** — the whole family flowing by generation
- 🔍 **Zoom & pan** — explore the full tree freely
- 👤 **Click any person** — see their name, relationship, birthday and family side
- 🎂 **Birthday panel** — upcoming birthdays at a glance
- 🔀 **Move a branch** — in Edit, use "Connected to" to re-attach a person (and everyone under them) to someone else
- 🔐 **Admin sign-in** — email magic link (no password); only the admin account can delete, enforced by a Supabase row-level-security policy
- ➕ **Add family members** — connected live via Supabase
- 🎨 **Color coded** by family side:
  - 🟡 Gold — Bettadapura
  - 🔴 Red — Thangli
  - 🔵 Blue — Banerjee
  - 🟣 Purple — Core / Both

---

## Built With

- HTML5, CSS3, Vanilla JavaScript
- [D3.js v7](https://d3js.org/) — interactive tree visualization
- [Supabase](https://supabase.com/) — database & authentication (free tier)
- [DigitalOcean App Platform](https://www.digitalocean.com/products/app-platform/) — hosting (free static site)

---

## Local Development

No build step needed. Just open `index.html` in your browser or use VS Code Live Server.

```bash
git clone https://github.com/SreenivasBR/bt-family-tree.git
cd bt-family-tree
code .
# Right click index.html → Open with Live Server
```

---

## Deploy

Every push to `main` auto-deploys to DigitalOcean.

```bash
git add .
git commit -m "your message"
git push
# Live in ~2 minutes
```

---

## Roadmap

- [x] Login with email magic link (Supabase Auth)
- [x] Edit, move & delete (admin) family members
- [ ] Photo upload per person
- [x] Search by name
- [ ] Birthday email reminders
- [ ] Mobile responsive layout
- [ ] Custom domain

---

*Built with HTML, D3.js & Supabase. Our roots run deep. 🌳*
