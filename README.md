# Friends Game Zone — website

Two files. No build step, no dependencies.

```
index.html
media/paddles.jpg
```

Keep that structure. If `media/` isn't next to `index.html`, the photo breaks.
Do not upload this README to the server — it's for you.

---

## Editing content

Everything you'd normally want to change lives in one place: the `const SITE = {…}`
block near the bottom of `index.html`, just inside `<script>`.

| Field | What it controls |
|---|---|
| `name` | Business name used in reservation messages |
| `phoneShow` / `phoneDial` | Displayed number / number that dials |
| `whatsapp` | Digits only, no `+` or spaces — `251708029422` |
| `email` | Where the email button sends |
| `addressHTML` | Address block (use `<br>` for line breaks) |
| `mapQuery` | What Google Maps searches for |
| `instagram` / `telegram` / `tiktok` | Full URLs. Left empty, the icon deletes itself |
| `announce` | The orange scrolling bar at the top |

Prices are in the HTML: search for `rate-row` (pricing table) and `class="rate"` (cards).

### Announcement bar before you open

Right now it reads "Open 24 hours." Until the room is actually running, change it to
something like `"Opening soon in Bole — reserve for opening week"` and build a list.

---

## Swapping in photos and video

Every illustration is a drop-in slot. Put your file in `media/`, then:

**Photo** — replace the whole `<svg …>…</svg>` with:

```html
<img src="media/table-1.jpg" alt="Match on table 1" loading="lazy">
```

**Video (self-hosted)**:

```html
<video src="media/room.mp4" autoplay muted loop playsinline></video>
```

**Video (YouTube)** — the big one in "The room" is already a YouTube player.
To change which video: find `data-yt="zt9emvSlceE"` and swap the ID.
It loads only when someone clicks play, so it costs nothing on page load.

Shrink photos before uploading, or the site will crawl on mobile data.
Aim under 200 KB each, roughly 1600px wide, saved as JPEG at 80–85% quality.

---

## Hosting at gamezone.yichalal.ai

Two routes. Which one depends on where `yichalal.ai` is hosted.

### A. Your existing web host has cPanel (most shared hosting)

1. cPanel → **Domains** (or "Subdomains").
2. Create subdomain: `gamezone`, root domain `yichalal.ai`. It suggests a document
   root like `/home/user/gamezone` — accept it and note the path.
3. **File Manager** → open that folder → upload `index.html`.
4. Inside the same folder, create a folder named `media` → upload `paddles.jpg` into it.
5. cPanel → **SSL/TLS Status** → run AutoSSL so it serves over `https://`.
6. Visit `https://gamezone.yichalal.ai`.

No DNS editing needed — cPanel creates the record for you.

### B. Static host (Netlify, Vercel, Cloudflare Pages)

1. Deploy the folder to the host (drag-and-drop or connect a Git repo).
2. In the host's dashboard: **Add custom domain** → `gamezone.yichalal.ai`.
3. Wherever `yichalal.ai`'s DNS lives, add a **CNAME**:

   | Type | Name | Value |
   |---|---|---|
   | CNAME | `gamezone` | the host's target, e.g. `yoursite.netlify.app` |

   TTL: automatic or 3600.
4. Wait for propagation (usually minutes, up to a few hours) and let the host
   issue the certificate automatically.

**Don't use an A record pointing at an IP unless the host gives you one** — CNAME is
correct for these platforms and survives their IP changes.

### Checking it worked

- `https://` shows a padlock, no warning
- The paddles photo loads in "The room" (if not, `media/` is in the wrong place)
- Reservation buttons open WhatsApp and your mail app
- Paste the link in WhatsApp — the preview shows the paddles photo

---

## Known limitation: the email button

The email button uses `mailto:`, which opens whatever mail app the visitor has.
On some phones there is no mail app configured, so nothing happens.

To make email arrive reliably, sign up at [formspree.io](https://formspree.io)
(free tier is enough), and the form can post there instead. WhatsApp is the more
reliable channel in Ethiopia regardless — keep it as the primary button.
