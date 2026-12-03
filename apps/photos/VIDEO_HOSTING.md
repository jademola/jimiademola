# Hosting Portfolio Videos with R2

This guide describes a direct-file setup for the Astro portfolio in `apps/photos`: R2 stores the web-ready videos and poster images, and a custom domain serves them to the browser. The existing Vimeo-based page is [`src/pages/videos.astro`](src/pages/videos.astro).

## 1. Choose a delivery approach

Use **R2 with MP4 files** for a small, curated portfolio when you want to manage the video exports yourself. R2 stores and serves files; it does not encode videos or automatically switch quality based on the viewer's connection.

Use **Cloudflare Stream** if you want managed encoding and adaptive bitrate playback. Stream generates multiple resolutions and serves HLS/DASH; it has separate storage and delivery pricing. See [Stream pricing](https://developers.cloudflare.com/stream/pricing/) and [using your own player](https://developers.cloudflare.com/stream/viewing-videos/using-own-player/).

## 2. Prepare web-ready video files

Keep original masters separately. Export delivery copies as MP4 with H.264 video and AAC audio. For example, using FFmpeg:

```sh
ffmpeg -i input.mov \\
  -c:v libx264 -preset slow -crf 20 -pix_fmt yuv420p \\
  -c:a aac -b:a 160k \\
  -movflags +faststart \\
  boxer.mp4
```

`-movflags +faststart` moves MP4 metadata to the beginning of the file, which helps playback start before the entire file has downloaded. Adjust `-crf` to balance image quality and file size; lower values generally mean higher quality and larger files.

Create a poster image for each video. A still frame exported from the video works well; use a compressed WebP or JPEG rather than a full-resolution frame.

## 3. Create and connect an R2 bucket

1. Create a bucket in Cloudflare R2.
2. Upload each video and poster. Use stable, versioned object keys, for example:

   ```text
   videos/boxer-v1.mp4
   posters/boxer.webp
   videos/walkout-v1.mp4
   posters/walkout.webp
   ```

3. In the bucket's **Settings**, add a custom domain such as `media.photos.jimiademola.com`.
4. Use this custom domain in production. The `r2.dev` URL is intended for development and is rate-limited.

See Cloudflare's [public bucket documentation](https://developers.cloudflare.com/r2/buckets/public-buckets/) for domain setup. The domain must be available in the Cloudflare account's zone.

## 4. Set content types and cache headers

Set each MP4's content type to `video/mp4`, and each poster's content type to its image type, such as `image/webp`.

For files whose names change when the content changes, long-lived caching is appropriate:

```http
Cache-Control: public, max-age=31536000, immutable
```

For example, upload a changed video as `boxer-v2.mp4` instead of replacing `boxer-v1.mp4`. The new URL avoids visitors receiving a cached older version.

MP4 is included in Cloudflare's default cached file extensions. After setup, check the response headers for a media URL and confirm caching behaves as expected. If needed, use a Cache Rule on the media hostname. See [default cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/) and [Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/).

## 5. Render videos in Astro

Replace the Vimeo iframe list in [`src/pages/videos.astro`](src/pages/videos.astro) with R2-backed video sources. This keeps the list explicit in the page and lets the browser load only the video a visitor chooses to play:

```astro
---
import Layout from '../layouts/Layout.astro';

const mediaBase = 'https://media.photos.jimiademola.com';

const videos = [
  {
    title: 'Boxer',
    src: `${mediaBase}/videos/boxer-v1.mp4`,
    poster: `${mediaBase}/posters/boxer.webp`,
    width: 1920,
    height: 1080,
  },
  {
    title: 'Walkout',
    src: `${mediaBase}/videos/walkout-v1.mp4`,
    poster: `${mediaBase}/posters/walkout.webp`,
    width: 1920,
    height: 1080,
  },
];
---

<Layout title="Video">
  <main>
    <header class="site-header">
      <h1>Jimi Ademola</h1>
      <p>Video</p>
    </header>

    <div class="videos">
      {videos.map(({ title, src, poster, width, height }) => (
        <article class="video-card">
          <div class="frame" style={`aspect-ratio: ${width} / ${height}`}>
            <video
              controls
              playsinline
              preload="none"
              poster={poster}
              aria-label={title}
            >
              <source src={src} type="video/mp4" />
              Your browser does not support HTML video.
            </video>
          </div>
          <h2>{title}</h2>
        </article>
      ))}
    </div>
  </main>
</Layout>

<style>
  .videos {
    max-width: 1200px;
    margin: 0 auto;
    padding: 1rem 2rem 3rem;
  }

  .video-card {
    margin-bottom: 2rem;
  }

  .frame {
    position: relative;
    overflow: hidden;
    background: #111;
  }

  video {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: contain;
  }
</style>
```

`preload="none"` prevents the browser from preloading every full video when the page loads. The poster provides a preview; playback starts when the visitor presses play.

## 6. Check seeking and playback

Test each video URL in a browser and confirm the player can seek. A byte-range request should receive `206 Partial Content` with a `Content-Range` header. You can inspect a small range with `curl`:

```sh
curl -sS -D - -o /dev/null \\
  --range 0-1023 \\
  https://media.photos.jimiademola.com/videos/boxer-v1.mp4
```

R2 supports ranged reads. If you later put a Worker between the browser and R2, the Worker must return the correct partial-content response for range requests. Cloudflare's [R2 range-request example](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/) shows the required behavior.

Test on a phone and on a slower connection as well. A single MP4 has only one encoded quality level; it will not automatically switch to a smaller rendition if the connection struggles. For automatic quality selection, use Stream or create and serve an adaptive HLS/DASH set.

## Cloudflare references

- [R2 public buckets and custom domains](https://developers.cloudflare.com/r2/buckets/public-buckets/)
- [R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- [Cloudflare cache behavior](https://developers.cloudflare.com/cache/concepts/default-cache-behavior/)
- [Cache Rules](https://developers.cloudflare.com/cache/how-to/cache-rules/)
- [R2 range requests from Workers](https://developers.cloudflare.com/r2/api/workers/workers-api-usage/)
- [Cloudflare Stream playback with your own player](https://developers.cloudflare.com/stream/viewing-videos/using-own-player/)
