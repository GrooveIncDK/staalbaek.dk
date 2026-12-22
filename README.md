# staalbaek.dk

Website for Stålbækgård, **www.staalbaek.dk** (set in `CNAME`).

## Structure

Static site with no build step. The pages follow the farm's past, present and future.

- `index.html`, `kontakt.html`: home page and contact page
- `fortid/`: the past (animals, former products, restaurant)
- `nutid/`: the present (the farm, fruit and vegetables, sustainability, our choices, about us)
- `fremtid/`: the future
- `gaardbutik/`: the farm shop, Hindsholm Gårdbutik
- `assets/css/site.css`, `assets/js/site.js`: shared stylesheet and script
- `assets/js/translations.js`: Danish, English and German text
- `images/`: image files, sorted by section
- `ghg.pdf`, `report.pdf`: the published CO2e documents, linked from the home page. Keep the file names, since the links use the full address
- `staalbaek-image-inventory.md`: list of the images on the old site
- `Backup site/`, `OLDSITE/`: earlier versions. Do not edit them

## Languages

Danish, English and German. A text change is made in `translations.js` in all three languages.

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.
