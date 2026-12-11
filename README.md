# MotionWall website media

Sample wallpaper videos and pictures for the [MotionWall](https://github.com/siddharth1712/MotionWall)
website, served through jsDelivr so they load quickly everywhere: `flow` for the top of the page,
`neon-city`, `water` and `rain` for the samples, `black-hole` for the Lock Screen band, and `widgets.jpg`. `previews/` holds the
pictures the app shows for its samples.

## Sample videos in the app

MotionWall's **Wallpaper** window reads `samples.json` from this repo's `main` branch. Each
entry points at a file on the [`samples-v1` release](https://github.com/siddharth1712/motionwall-media/releases/tag/samples-v1)
and gives its exact size and SHA-256, which the app checks after downloading. To add a sample,
upload the video to a release, add an entry here, and push. No app update is needed.
