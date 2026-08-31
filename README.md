# Real-ESRGAN 4K video upscaler

`realesrgan-4k` upscales a video with the NCNN Vulkan build of Real-ESRGAN, then encodes an H.264 MP4. It preserves the source aspect ratio and can process one file or every supported video in a directory.

## Requirements

- Bash 4+ (Linux is the intended environment)
- `ffmpeg` and `ffprobe`
- `python3`
- A working [Real-ESRGAN NCNN Vulkan release](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan) and compatible model files

The default configuration uses the `realesrgan-plus-x2` model. A Vulkan-capable GPU and drivers are required by that executable.

## Setup

Clone this repository, then create your private machine-specific configuration:

```bash
cp realesrgan-4k.conf.example realesrgan-4k.conf
chmod +x realesrgan-4k
```

Edit `realesrgan-4k.conf` and set `REALESRGAN` to the executable and `MODELS` to its model directory. The active config file is excluded by `.gitignore`, while the example is safe to commit.

At minimum, the model directory must contain files matching `MODEL_NAME`, for example:

```text
realesrgan-plus-x2.param
realesrgan-plus-x2.bin
```

You may keep a config anywhere and select it without modifying the repository:

```bash
REALESRGAN_CONFIG=/path/to/my.conf ./realesrgan-4k input.mp4 4k
```

Configuration files are Bash source files, enabling values such as `$HOME/path`. Only use config files you trust.

## Usage

```bash
./realesrgan-4k <video> <720p|1080p|2k|4k> [-s]
./realesrgan-4k ALL <720p|1080p|2k|4k> [directory] [-s]
```

Examples:

```bash
# One video; writes clip_4k.mp4 next to clip.mp4.
./realesrgan-4k clip.mp4 4k

# All supported videos in ./clips.
./realesrgan-4k ALL 1080p ./clips

# Shut down 15 seconds after the full batch finishes (Ctrl+C cancels countdown).
./realesrgan-4k ALL 4k -s
```

`ALL` mode scans only the specified directory (not subdirectories) and skips files whose names already end in `_720p`, `_1080p`, `_2k`, or `_4k` before their extension.

## Tuning

All machine- and workload-specific settings live in `realesrgan-4k.conf`:

- `GPU` selects the GPU index.
- `TILE` controls tile size. Larger tiles can reduce visible seams but require more VRAM.
- `JOBS` is Real-ESRGAN's `load:process:save` thread count. Keep its middle value low with a large `TILE`.
- `WORKERS` runs concurrent Real-ESRGAN processes. Begin with `1`; more workers on one GPU can exhaust VRAM or hit Vulkan initialization races.
- `MIN_TILE` and `TILE_STEP` control automatic fallback after an out-of-memory failure.
- `TTA=1` enables test-time augmentation. It may improve results but is substantially slower.
- `CRF` and `PRESET` control the final H.264 encode. Lower CRF generally means higher quality and larger files.
- `MODEL_NAME` and `UPSCALE_FACTOR` must correspond to the installed model.

On a failure, `KEEP_TEMP_ON_ERROR=1` preserves extracted frames and intermediate stages beside the input video, allowing a later run to reuse completed work. Set it to `0` to remove them automatically.
