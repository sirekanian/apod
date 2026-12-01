# Astronomy Picture of the Day

This repository contains pictures from https://apod.nasa.gov optimized for thumbnails.

Thumbnails are updated using the shell script [`apod.sh`](apod.sh). The script
uses [apod-api](https://github.com/nasa/apod-api) to get images and [imagemagick](https://imagemagick.org) to
optimize them.

## How to use

For using thumbnails replace the host of the original image from `apod.nasa.gov` to `sirekanian.com`.

For example if you have an image with url:<br>
https://science.nasa.gov/wp-content/themes/nasa-child/assets/images/nasa-logo@2x.png

The thumbnail url will look like this:<br>
https://sirekanian.com/apod/

## NASA Science

Copyright: (empty)

[![the picture of the day][1]][2]

_Explanation: What happens to a small asteroid if you crash something into it? That is what NASA's DART mission found out in 2022 when visiting the asteroid pair of Didymos and its target moonlet Dimorphos. The goal was planetary defense -- to see if a potentially hazardous asteroid could be effectively deflected. Humanity learned that, indeed, sometimes it can. To find out more details of what happened, though, ESA launched the Hera mission, which arrived in late October to image the asteroid pair. In the featured Hera image, the larger Didymos looks just like it used to -- but impacted Dimorphos, on the upper left, does not. Close inspection shows that smaller Dimorphos now has a new flattened region roughly the size of a stadium. This region will be closely studied to see how future Earth-defense impactors might be even better designed.Tomorrow's picture: a bell						_

## Usages

The repository is used by [Spacetime][3] android application.

[1]: 

[2]: https://science.nasa.gov/wp-content/themes/nasa-child/assets/images/nasa-logo@2x.png

[3]: https://github.com/sirekanian/spacetime
