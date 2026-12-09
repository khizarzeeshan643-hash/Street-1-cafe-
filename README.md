# Street 1 Cafe Website

One-page website for Street 1 Cafe, F-6/3, Islamabad.

## Files
- `index.html` : content and structure
- `style.css` : design, colours, animations, mobile layout
- `script.js` : menu data, WhatsApp/call buttons, gallery, and the embedded photos
- `README.md` : this guide

Keep the 3 code files in one folder and open `index.html`. Internet is needed for Google Fonts and the map.

## Set before going live
- **WhatsApp number:** top of `script.js` (`WHATSAPP`). The Google listing only has a landline (+92 51 2823431), so until a WhatsApp number is set, all buttons call the cafe instead.
- **Facebook and foodpanda links:** currently general links. Replace the `facebook.com` and `foodpanda.pk` links in `index.html` with the cafe's real pages.
- **Menu and prices:** edit the `MENU` object in `script.js`. Breakfast, pancakes and desi breakfast prices come from the latest menu photos (base price, before GST). Items marked "earlier menu" (starters, burgers, steaks etc.) come from 2024 photos and should be updated by the cafe.
- **Photos:** only one interior photo was available, shown in different crops. Replace with the cafe's own food and interior photos (`IMAGES` in `script.js`).
- **Colours:** `:root` variables at the top of `style.css`.
