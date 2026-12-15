# Sunshine International School

Single-page website for Sunshine International School: hero, about, academic
programmes, campus tour, gallery, admissions and an enquiry form.

## Running it

No build step and no dependencies. Open `index.html` in a browser, or serve the
folder:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## What is in here

| Section | Anchor |
| :--- | :--- |
| Hero and school intro | `#home` |
| About the school | `#about` |
| Academic programmes (pre-primary to senior) | `#academics` |
| Campus tour | `#campus` |
| Gallery | `#gallery` |
| Admissions | `#admissions` |
| Contact and enquiry form | `#contact`, `#enquire` |

## Notes

- Photos are placeholders from `picsum.photos`; swap them for real campus photos
  before publishing.
- The enquiry form is handled in the browser only. It validates input and shows a
  confirmation, but does not send anything — wire it to an endpoint (Formspree,
  your own API) before going live.
- Fonts come from Google Fonts, so the page needs a network connection to render
  as designed.
