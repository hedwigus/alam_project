# API Investigation Report — inspirasi-quran.vercel.app

**Date:** 2026-12-07
**Target:** https://inspirasi-quran.vercel.app/
**Framework:** Next.js (App Router, RSC)

---

## Summary

The site **does not expose a content JSON API**. All surah content (names, ayat counts, Arabic text, Indonesian taglines, video/audio links) is server-rendered into the page HTML via React Server Components (RSC flight payload). Content is baked into each page response — there is no client-side `fetch()` to retrieve surah data.

---

## API Endpoints Found

### 1. `GET /api/stats`

**Status:** 200 ✅
**Purpose:** Returns aggregate per-surah view/interaction counts.

**Response shape:**
```json
{
  "ok": true,
  "tampil": true,
  "satu": true,
  "stats": {
    "al-fatihah": {
      "baca": 295,
      "dengar": 99,
      "tonton": 39,
      "ringkas": 80,
      "story": 12
    },
    "al-mujadilah": {
      "baca": 104,
      "dengar": 21,
      "tonton": 0,
      "ringkas": 15,
      "story": 2
    }
    // ... 40+ surahs
  }
}
```

**Fields per surah:**
| Field | Meaning |
|-------|---------|
| `baca` | Read count |
| `dengar` | Listen (audio) count |
| `tonton` | Watch (video) count |
| `ringkas` | Summary view count |
| `story` | Story view count |

---

### 2. `POST /api/stats`

**Status:** 400 without valid body (expects specific payload)
**Purpose:** Log a user interaction with a surah.

**Request body (from client JS):**
```json
{
  "slug": "al-fatihah",
  "kind": "baca"
}
```

**Client-side call:**
```js
fetch("/api/stats", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ slug: e, kind: t })
});
```

---

### 3. `POST /api/track`

**Status:** 400 without valid body
**Purpose:** General page-view / event tracking.

**Request body (from client JS):**
```json
{
  "slug": "al-fatihah",
  "m": "...",
  "t": "...",
  "u": "...",
  "p": "...",
  "n": "..."
}
```

**Client-side call:**
```js
fetch("/api/track", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ slug: e, m: t, u: r, p: n })
});
```

---

## Content Delivery — How surah data reaches the browser

The site uses **Next.js App Router with React Server Components (RSC)**. Content is not fetched via API — it is streamed as an RSC flight payload inline in the HTML.

### Fetching a surah page

```
GET https://inspirasi-quran.vercel.app/story/al-fatihah
Header: RSC: 1
```

**Response:** `Content-Type: text/x-component`, ~20.7 KB

The response is an RSC flight payload containing the full surah record:

```
1:"$Sreact.fragment"
2:I[7421,["619","static/chunks/619-ba102abea3e3d0e4.js",...]]
...
```

### Homepage surah list

The homepage (`/`) contains 106 `self.__next_f.push()` flight chunks (~148 KB decoded) with the complete surah catalog:

```json
{
  "slug": "al-fatihah",
  "number": 1,
  "name": "Al-Fatihah",
  "arabic": "الفاتحة",
  "meaning": "Pembukaan",
  "aliases": ["Fatiha"],
  "tagline": "Percakapan yang Kita Ulang 17 Kali Sehari",
  "juz": 1
}
```

---

## Endpoints That Do NOT Exist (404)

| Path | Status |
|------|--------|
| `/api/surah/1` | 404 |
| `/api/story/al-fatihah` | 404 |
| `/story/al-fatihah.json` | 404 |
| `/_next/data/.../story/al-fatihah.json` | 404 |
| `/manifest.json` | 404 (use `/manifest.webmanifest` instead) |

---

## External Resources

| Resource | URL |
|----------|-----|
| Fonts (Amiri, Inter) | `fonts.googleapis.com` / `fonts.gstatic.com` |
| Open Graph image | `quraninspiration.vercel.app/opengraph-image.png` |
| Instagram | `instagram.com/quran.insp/` |
| YouTube | `youtube.com/@QuranInspiration` |

---

## Conclusion for the Android App

**No API reverse-engineering needed.** The Capacitor WebView app loads the live site and receives fully rendered content. The only client-side `fetch()` calls are analytics (`/api/stats`, `/api/track`) — these work transparently inside the WebView without modification.

There is no content API to consume or replicate; the site is self-contained server-rendered HTML.
