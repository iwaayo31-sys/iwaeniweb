# Orrane

A one-page luxury hotel website. It opens on a full-screen video that plays by itself. Scrolling takes over and moves through it: the street, up the tower, through the glass doors, into the suite. Large room pictures then slide sideways, the page opens onto the video again, full screen and playing by itself, and a booking form follows. The video plays once more behind the end of the page.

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
- **Booking form:** it does not send anywhere yet. In the `SITE` block, fill in `bookingEmail` (the guest's mail app opens with the request ready to send) or `formEndpoint` (the address of a form service).
- **What the video plays behind each part:** `windows` in the `SITE` block.
- **Video:** `media/film-first.mp4` is a light copy that starts at once. `media/film.mp4` (computers) or `media/film-small.mp4` (phones) takes over when it has loaded. All three must be the same film at the same length.

The hotel name, figures and prices are examples. The video was made with AI.
