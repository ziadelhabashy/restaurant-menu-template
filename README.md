# 🍽️ Restaurant menu with QR code

> **Restaurant Menu with QR Code – Free HTML Template**. A clean, mobile-first digital restaurant menu with categories, prices, dietary tags and a built-in QR code you can print for your tables.

A warm, simple menu page for a restaurant, cafe or food truck. Guests scan the QR code on the table and the menu opens on their phone. Tabs at the top jump to each section, and tags like Vegan, Spicy or New show under each dish. One button prints a table card with your QR code on it.

**Live demo:** https://ziadelhabashy.github.io/restaurant-menu-template/

![Preview](preview.png)

## Use it in 3 steps

1. **Get your own copy.** Click the green **Use this template** button at the top of this page, then **Create a new repository**. (Or click **Code → Download ZIP**.)
2. **Make it yours.** In your copy, open `index.html`, click the ✏️ pencil, change the text in the **EDIT THIS** block, and click **Commit changes**.
3. **Put it online.** Go to **Settings → Pages**, set *Branch* to `main` and folder `/ (root)`, and click **Save**. After a minute your page is at
   `https://YOUR-USERNAME.github.io/REPO-NAME/` and you can send that link.

## What to change

Open `index.html` and find the **EDIT THIS** block near the bottom:

```js
const CONFIG = {
  NAME: 'Your Restaurant',
  KICKER: 'Kitchen & coffee bar',
  TAGLINE: '...',
  ADDRESS: '...', PHONE: '...', HOURS: '...',
  CURRENCY: '$',                 // 'EGP ', '€', ...
  QR_LINK: '',                   // leave '' to use this page's own address
  SECTIONS: [
    { title: 'Breakfast', note: 'Served until 1 pm', items: [
      { name: 'Shakshuka', desc: '...', price: 8.5, tags: ['Vegetarian'] },
      ...
    ]},
    ...
  ],
  FOOTER: '...'
};
```

- Add, remove or rename sections and dishes freely. The tabs update by themselves.
- Once your page is online, click **Print table card** to print a big QR code for your tables (or press Ctrl+P).
- The QR code is made in the browser using the small open-source `qrcode-generator` library, so it needs internet.

## Good to know

- It's one file (`index.html`). No install, no build step. Open it in any browser to try it.
- Works on phones and computers.
- Fonts load from Google Fonts, so it needs internet.
- You can also host it on Vercel or Netlify by dragging the folder in.

## License

MIT. Free to use, change and share, for anyone.

## More free templates

- [Coming Soon Page with Countdown](https://github.com/ziadelhabashy/coming-soon-template) · [live demo](https://ziadelhabashy.github.io/coming-soon-template/)
- [Printable Resume Page](https://github.com/ziadelhabashy/resume-template) · [live demo](https://ziadelhabashy.github.io/resume-template/)
- [Link in Bio Page](https://github.com/ziadelhabashy/link-in-bio-template) · [live demo](https://ziadelhabashy.github.io/link-in-bio-template/)

## Keywords

restaurant menu template, digital menu, qr code menu, cafe menu website, free menu html, online menu, contactless menu, html template
