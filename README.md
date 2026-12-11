# MotionWall website media

Sample wallpaper videos and pictures for the [MotionWall](https://github.com/siddharth1712/MotionWall)
website, served through jsDelivr so they load quickly everywhere. They're shown for illustration and
aren't part of the app.

## Full-quality originals

`originals/` holds the full-quality videos, for the app. They're stored with Git LFS, so install
Git LFS before cloning (`git lfs install`), or the files arrive as small pointer files.

| File | Used for |
| --- | --- |
| `flow-brushstrokes-4k.mp4` | Website hero and "Flow" sample |
| `rain-shop-1080p.mp4` | "Rain" sample and final section |
| `water-1080p-hevc.mp4` | An earlier sample, taken off the site |

The files in the top folder are the website's smaller copies (`neon-city.mp4` is the first 30 seconds
of the Neon City sample; `black-hole.mp4`, the first 30 seconds of a 4K black hole clip, plays in
the Lock Screen band). They are ordinary Git files, not
LFS, because jsDelivr can't serve LFS files.

## Sample videos in the app

MotionWall's **Wallpaper** window reads `samples.json` from this repo's `main` branch. Each
entry points at a file on the [`samples-v1` release](https://github.com/siddharth1712/motionwall-media/releases/tag/samples-v1)
and gives its exact size and SHA-256, which the app checks after downloading. To add a sample,
upload the video to a release, add an entry here, and push. No app update is needed.
