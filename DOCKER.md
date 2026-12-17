# Docker Deployment for Photostream

This document explains how to deploy photostream using Docker with automatic file watching and rebuilding.

## Quick Start

Photostream provides two docker-compose configurations:

### Option 1: Using Pre-built Image (Recommended)

Use the official pre-built multi-platform image from GitHub Container Registry:

```bash
docker-compose up -d
```

This uses `docker-compose.yml` (symlinked to `docker-compose.prebuilt.yml`), which pulls the latest image from `ghcr.io/tom-burzynski/photostream:latest`.

### Option 2: Building Locally from Source

Build the Docker image locally from your current source code:

```bash
docker-compose -f docker-compose.build.yml up -d
```

This is useful for development or if you've made local modifications to the code.

---

**After starting the container:**

1. **Add photos to your originals folder:**
```bash
# Photos will be automatically processed when added
cp /path/to/photos/* ./originals/
```

2. **View generated site:**
The processed gallery will be available in the `./site` directory and at `http://localhost:8080`.

## Configuration

### Environment Variables

Both compose files read their values from a `.env` file. Create it before the first start:

```bash
cp .env_template .env
```

#### Gallery Build Settings
- `PREVIEW_HEIGHT=400` - Maximum height for preview images
- `PRELOAD_COUNT=20` - Number of images to preload for LCP optimization
- `PAGE_SIZE=30` - Photos per page for infinite scroll
- `WORKERS=4` - Number of worker threads for processing

Note: Gallery row height is controlled by CSS (40vh by default). Edit `templates/index.html` to customize.

#### Image Processing
- `RENAME=false` - Rename the source photos to their EXIF date and time
- `GEOCODE=false` - Look up city and country from GPS coordinates (requires internet)
- `REGEOCODE=false` - Retry photos whose earlier lookup found no location

#### Site
- `TITLE`, `DESCRIPTION`, `FOOTER`
- `LINK1_TITLE`, `LINK1_URL` to `LINK3_TITLE`, `LINK3_URL` - Footer links

#### File Watcher Settings
- `WATCH_DELAY=5` - Seconds between checks for changed photos
- `RUN_ON_STARTUP=true` - Build the gallery when the container starts
- `WEB_SERVER_PORT=8080` - Port of the preview web server inside the container (`0` turns it off)

### Publishing the Gallery

Mount the folder your web server serves to `/app/site`; see the commented examples in the compose files. The image contains neither rsync nor rclone, so `DEPLOY` and `DEPLOY_METHOD` do not work in the container.

### Volume Mappings

The container expects these volumes to be mounted:

- `./originals:/app/originals` - Source photos directory (add `:ro` if `RENAME` is off)
- `./site:/app/site` - Generated gallery output directory
- `./cache:/app/cache` - Metadata cache (holds GPS coordinates, so it stays out of the published site; without this mount it is rebuilt on every container start)

## Building the Image

### Local Build
```bash
docker build -t photostream .
```

### Using Docker Compose
```bash
docker-compose build
```

## Container Management

### View Logs
```bash
docker-compose logs -f photostream
```

### Restart Container
```bash
docker-compose restart photostream
```

### Stop Container
```bash
docker-compose down
```

### Manual Gallery Rebuild
```bash
docker-compose exec photostream python3 build.py /app/originals --out-dir /app/site --cache-dir /app/cache
```

## File Watching Behavior

The container checks `/app/originals` every `WATCH_DELAY` seconds for photos that were added, changed or removed. It polls because file events from a macOS host do not reach the container.

**Supported image formats:** JPG, JPEG, PNG, GIF, WebP, TIF, TIFF, BMP, HEIC, HEIF

**Processing flow:**
1. Change detected → Wait until nothing changes for `WATCH_DELAY` seconds
2. Build gallery if images are present
3. Log results

## Deployment Platforms

This Docker setup works on:

- **Local development** with Docker Desktop
- **VPS/Cloud servers** (DigitalOcean, Linode, AWS EC2)
- **Container platforms** (AWS ECS, Azure Container Instances)
- **Home servers** with Docker support
- **NAS devices** with Docker (Synology, QNAP)

## Troubleshooting

### Container won't start
- Check that `.env` exists: `cp .env_template .env`
- Check volume paths exist: `mkdir -p originals site cache`
- Verify permissions on mounted directories
- Check logs: `docker-compose logs photostream`

### File changes not detected
- Ensure originals volume is mounted correctly
- Check file permissions (container runs as root)
- Verify supported image file extensions

### Build failures
- Check available disk space in site volume
- Monitor memory usage with high WORKERS setting
- Verify image files aren't corrupted

## Performance Tuning

- **WORKERS**: Set to number of CPU cores for optimal processing
- **PREVIEW_HEIGHT**: Lower values = smaller files, faster loading (recommended: 300-400px)
- **WATCH_DELAY**: Increase for batch uploads to avoid multiple rebuilds
- **Volume placement**: Use SSD storage for better I/O performance