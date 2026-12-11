# Hydrant link maker

Type Singapore public hydrant numbers (DPH / GH / TPH) and get:

- Google Maps route links through all the hydrants (split into parts of up to 10 stops)
- A pin link for each hydrant
- A ready-to-send WhatsApp message
- A `.kml` file to import into Google My Maps, so there's one shareable map with every hydrant pinned

Everything runs in the browser. There's no server and no login.

## Files

- `index.html`: the tool
- `hydrants.json`: 20,000 hydrants as `[id, lat, lng, road, location]`

## Data source

Taken from a user-made Google My Maps, "Public HYD 01 - LTA NOOR" (first 20,000 public hydrants, published May 2025). It is not an official SCDF or PUB dataset, so check it against your own records before operational use.
