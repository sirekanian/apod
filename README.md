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

_Explanation: Sometimes, the Moon visits the Pleiades. Technically, this means that the orbit of our Moon takes it nearly in front of the famous Pleiades star cluster, which is far in the distance. The technical term for the event is a conjunction, and the Moon is famous for its passings near all planets and several well-known bright stars. The Moon's tilted and precessing orbit makes occultations -- when it passes directly in front of part of the Seven Sisters star cluster -- bunchy, with the current epoch starting in 2023 and continuing monthly until 2029. After that, though, the next occultation won't occur until 2042. Taken from Dhaka, Bangladesh, last week, the featured image is a composite where previous exposures of the Pleiades taken nearby were digitally added to bring up the star cluster's iconic blue glow. The full Moon captured, known in some cultures as a Beaver Moon, was slightly closer than usual, causing its larger-than-usual appearance known as a supermoon.Tomorrow's picture: open space						_

## Usages

The repository is used by [Spacetime][3] android application.

[1]: 

[2]: https://science.nasa.gov/wp-content/themes/nasa-child/assets/images/nasa-logo@2x.png

[3]: https://github.com/sirekanian/spacetime
