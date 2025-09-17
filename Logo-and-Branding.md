## Size and layout

The image is displayed at about 64 pixels tall.  Width is automatic to preserve aspect ratio.

A square or near square logo looks best at this size.  Aim for at least 256 by 256 pixels in the source so the result looks crisp.

If you use a PNG with transparency, the page background shows through.  The current background color is `#0f172a`.

## Color and contrast tips

* Prefer a logo with a clear silhouette and enough contrast against a dark background.  
* If you must use a JPEG with a white matte, consider adding a small outer glow or a subtle rounded corner inside the image so it feels intentional.  
* Avoid very thin strokes at small sizes.  They tend to shimmer on some displays.  

## Performance and caching

* Keep the image under about 100 KB when possible.  Tools like ImageOptim or Squoosh can reduce size without visible quality loss.  
* The app appends a short cache token to the image URL.  This encourages browsers and content delivery networks to fetch a fresh copy after updates.  

## Troubleshooting

**Logo not showing**

* Confirm the exact file name and letter case.  Use `RamrattanLogo.png` or `RamrattanLogo.jpg`.  
* Make sure the file sits in the same server folder as the PHP page.  
* Hard refresh the page to bypass cache.  

**Logo looks soft or blurry**

* Use a higher resolution source.  At least 256 by 256 pixels is a good starting point.  

**Logo shows a white box**

* That means the file is a JPEG without transparency.  Switch to a PNG if you want the page background to show through.  

## Brand safety

The page never modifies the logo image.  It only scales it down with CSS while keeping aspect ratio.  

The anchor uses `target="_blank"` and `rel="noopener"` for safety and performance.
