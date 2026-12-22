# Orrane

A one-page luxury hotel website. It opens on a full-screen video that plays by itself. Scrolling takes over and moves through it: the street, up the tower, through the glass doors, into the suite. After that come a sideways section through the rooms, the suites, a full-screen view and a booking form.

## See it on your computer

The page needs a small web server. Opening `index.html` directly will show the picture but not the video.

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Put it online

It is a plain website with no build step. Any static host works: GitHub Pages, Netlify or Vercel. Use this folder as it is.

## Change things

- **Names, suites, prices, pictures:** the `SITE` block near the top of the script in `index.html`.
- **Colours and fonts:** the first lines of the style block in `index.html`.
- **Booking form:** it does not send anywhere yet. Put the address of a form service in `formEndpoint` in the `SITE` block.
- **Video:** `media/film.mp4` for computers and `media/film-small.mp4` for phones.

The hotel name, figures and prices are examples. The video was made with AI.
