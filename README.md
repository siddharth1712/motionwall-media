# MotionWall website media

Sample wallpaper videos and pictures for the [MotionWall](https://github.com/siddharth1712/MotionWall)
website, served through jsDelivr so they load quickly everywhere. They're shown for illustration and
aren't part of the app.

## Full-quality originals

`originals/` holds the full-quality videos, for the app. They're stored with Git LFS, so install
Git LFS before cloning (`git lfs install`), or the files arrive as small pointer files.

| File | Used for |
| --- | --- |
| `silver-surfer-4k.mp4` | Website hero ("Silver") |
| `silver-surfer-4k-forward-and-back.mov` | The same, made to loop smoothly |
| `flow-brushstrokes-4k.mp4` | "Flow" sample and Lock Screen band |
| `rain-shop-1080p.mp4` | "Rain" sample and final section |
| `water-1080p-hevc.mp4` | An earlier sample, taken off the site |

The files in the top folder are the website's smaller copies. They are ordinary Git files, not
LFS, because jsDelivr can't serve LFS files.
