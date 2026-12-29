# The Oak

A white oak, planted at midnight Eastern time on January 1, 2027, growing at roughly the speed of a real one.

It's a single web page with one tree on it. In its first summer it reaches about a hand's height. It should be taller than a person by 2033, pass fifty feet around 2091 and pass seventy feet in the late 2130s. It follows the seasons of the North Carolina Piedmont. It comes into leaf in early April, with new leaves that are pink and silver at first. It turns deep red and purple from late October and is bare by early December. While it's young it holds on to some dead brown leaves through winter, as young oaks do.

> Planted January 1, 2027. Expected to reach maturity around 2150.
> Nobody reading this will see it finished.

## How it works

Nothing is stored and nothing runs on a server. The whole thing is `index.html`, with no libraries, fonts or network requests.

- **Growth** follows a Chapman–Richards height curve for an open-grown white oak. Each year's growth is scaled by that year's weather.
- **Weather** comes from a fixed seed: wet springs, droughts, late April frosts, hurricanes, ice storms and mast years (big acorn crops, which white oaks produce irregularly). It's the same for everyone and never changes.
- **Shape** comes from the same seed. Every branch and twig already exists in the code and "arrives" when the tree is old enough. Young, it's a leafy oval on a single leader. Grown in the open, it later forks low into a few thick, climbing stems that carry a broad, rounded head. Young side shoots are shed as the tree grows up, and now and then a hurricane or an ice storm takes a branch.
- **The acorn** sprouts a root in the fall, as white oak acorns do, so it goes into the ground with its root already out and the shoot comes up in April.
- **Rings**: the trunk's width is the sum of its growth rings. The *Rings* panel shows a slice across the base. Tap a ring to see that year's weather. Below it is a log of notable years.
- **Sky** follows the viewer's local time of day. The seasons and day length follow North Carolina, and the calendar runs on Eastern time.

Because the tree is computed from the date, any copy of this file shows the same tree at the same stage. If the site goes away, someone can host the file elsewhere and the tree carries on.

## Previewing another date

Add `?date=` to the URL to see the tree on any day, for example:

- `?date=2027-04-20`: the first leaves
- `?date=2045-11-05`: fall color, aged 19
- `?date=2150-06-20`: midsummer, 124 years old
- `?date=2121-01-20T21:30`: a winter night

## Future ideas

Plant other North Carolina natives on the same calendar, weather and rings, each with its own growth curve, shape and leaves:

- **Eastern redbud**: a small, short-lived tree, 20 to 30 feet and often wider than tall. Magenta-pink flowers in late March come before the leaves and grow right on the bark. Heart-shaped leaves turn yellow in fall, and flat seed pods hang on through winter. It lives 20 to 50 years, so a viewer could see its whole life.
- **Eastern white pine**: tall and tiered, with soft needles in bundles of five and long cones.
- **Hickory** (shagbark or mockernut): close to the oak in shape, with compound leaves, bright yellow fall color, shaggy bark and nuts.
- **Native azalea** (flame, pinxterbloom or piedmont): a shrub under about 15 feet, shown close up, with flowers each spring.

## Hosting

It's one static file, so any static host works.

**Cloudflare Pages (connected to this repo):** Workers & Pages → Create → Pages → Connect to Git → pick this repo. Leave the framework preset as *None*, the build command empty and the output directory `/`. Every push redeploys.

**GitHub Pages (a free mirror):** Settings → Pages → Deploy from a branch → `main`, `/ (root)`.
