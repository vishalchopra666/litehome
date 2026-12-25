# litehome


**Demo** - [![Live Demo](https://shields.io)](https://mylitehome.blogspot.com)

# Personal Startpage

A minimalist, single-file personal startpage built with plain **HTML**, **CSS variables**, and **vanilla JavaScript**. Zero frameworks, zero build steps, and designed to be hosted effortlessly on **Blogspot**, **Netlify**, or any static host.

---

## Features

* **Home View:** Profile photo, name & tagline, social links, quick website links, live date widget, interactive monthly calendar, temporary **Pinned** cards section, and a Microsoft Start–style photo gallery with click-to-preview lightbox.
* **Modular Profile Views:** Class-based `Profile` architecture where each profile has its own embedded `<script type="application/json">` data block, skeleton loading state, client-side search, `Newest / Oldest` sort toggle, and auto-generated tag filter pills.
* **Temporary Pin to Home:** Pin any card from any profile to your Home view. References (`{ profileId, cardId }`) are saved in `localStorage` so updating a card in JSON automatically updates the pinned card on Home.
* **Settings View:** Saved in `localStorage`:
  * **Themes:** Light, Dark, and Warm presets
  * **Fonts:** Sans, Serif, and Mono
  * **Profile Picture:** Visual picker driven by the `avatars` array in your Home JSON
  * **Visible Profiles:** Toggle profiles on/off in the top navigation bar to reduce distraction
  * **Reset:** One-click reset to defaults
* **Responsive & Lightweight:** Mobile-friendly grids, lazy-loaded images, and automatic SVG fallback thumbnails when an image URL is missing or fails to load.

---

## How to Use / Host

1. Download or copy `index.html`.
2. **Blogspot:** Paste the contents into a static page / theme HTML editor. Updating your links later is as simple as editing the JSON blocks inside `<script type="application/json">`.
3. **Netlify / GitHub Pages:** Drop `index.html` into a folder and deploy directly—no build command required.

---

## How to Customize

### 1. Edit the Home Section (`json-home-config`)

Update your name, tagline, avatars, social links, quick links, and gallery photos inside:

```html
<script type="application/json" id="json-home-config">
{
  "name": "Your Name",
  "tagline": "Personal startpage & curated links",
  "avatars": [
    { "id": "default", "label": "Classic", "url": "https://example.com/avatar.jpg" }
  ],
  "socials": [
    { "label": "GH", "title": "GitHub", "url": "https://github.com" }
  ],
  "links": [
    { "label": "My Blog", "url": "https://example.com/blog" }
  ],
  "gallery": [
    { "title": "Morning Desk", "subtitle": "Quiet workspace", "url": "https://example.com/photo.jpg" }
  ]
}
</script>
```

### 2. Add a New Profile

Adding a new profile takes just **two steps**—no layout or filter code changes needed:

1. Add a new JSON block inside `index.html`:

```html
<script type="application/json" id="json-profile-bookmarks">
[
  {
    "id": "b1",
    "title": "Example Link",
    "text": "Short description of this link.",
    "url": "https://example.com",
    "image": "",
    "date": "2026-12-20",
    "tags": ["TagOne", "TagTwo"]
  }
]
</script>
```

2. Register a new `Profile` instance in the `profiles` array:

```javascript
const profiles = [
  new Profile('reading', 'Reading', 'json-profile-reading'),
  new Profile('tools', 'Tools', 'json-profile-tools'),
  new Profile('notes', 'Notes', 'json-profile-notes'),
  new Profile('bookmarks', 'Bookmarks', 'json-profile-bookmarks') // <-- new line
];
```

The new profile will automatically appear in the top navigation bar, support search/tags/pinning, and show up in **Settings → Visible Profiles**.

---

## Local Storage Keys

* `startpage_settings_v1` — Stores theme, font, selected `avatarId`, `hiddenProfiles`, and `lastView`.
* `startpage_pins_v1` — Stores temporarily pinned card references (`[{ profileId, cardId }]`).

---

## License

Free to use, modify, and host for personal or public projects.


## Author
1. [Vishal Chopra](https://vishalchopra.in)
2. [Vishal Chopra's Blog](https://vishalchopra666.blogpost.com)
3. [Vishal Chopra Twitter Profile](https://twitter.com/vishalchopra666)
4. [Vishal Chopra's Facebook](https://facebook.com/vishalchopra666)

