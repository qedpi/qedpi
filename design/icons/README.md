# Icons

The chosen icon has two forms in `dev-services.yaml`: `pi-tombstone-bare.svg` is the mark alone on transparent (`icon:`), which panels draw straight onto their rows and robots, and `pi-tombstone.svg` is the same drawing on its indigo tile (`app_icon:`), for hosts that own the icon's shape. The others are kept as alternates.

| File | Idea | Why not the app icon |
|---|---|---|
| `pi-tombstone.svg` | Pi closed by the square that ends a proof: the name itself | In use: carries both halves of the name |
| `pi-disc.svg` | Pi on a gold disc | Drops Q.E.D., half of the name |
| `profile-card.svg` | A profile card with a portrait and the page's language donut | Describes the page, but it is too fine at panel size and doesn't say whose it is |

The bare mark is checked at 32 and 20 px on the panel's backgrounds (`#24282a`, `#2f3a40`), the robots' `#D97757` and mid gray. Its white strokes vanish on white, so a light surface takes the tile.
