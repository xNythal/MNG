# MNG

**Mango Network Graphics**

MNG is a simple binary media container format designed as an experiment in learning how binary file formats work.

It stores video as a sequence of independently LZ4-compressed RGBA frames, with a small fixed-size header describing the video dimensions and playback frame rate.

## Features

- Binary file format with a fixed-size header
- 16-bit image width and height
- 8-bit playback frame rate
- Raw RGBA pixel data
- Independently compressed frames using LZ4
- 32-bit length prefixes for compressed frames
- Video conversion to and from MNG
- Image export from MNG
- Frame-by-frame playback using Pygame
- Automatic looping during playback
- Frame-size validation when reading
- Big-endian integer encoding

## File specification

All multibyte integers use **big-endian byte order**.

### 1. Header

Every MNG file begins with an 8-byte header.

| Offset | Size | Type | Description |
|---:|---:|---|---|
| 0 | 3 bytes | ASCII | Magic bytes: `MNG` |
| 3 | 2 bytes | uint16 | Image width |
| 5 | 2 bytes | uint16 | Image height |
| 7 | 1 byte | uint8 | Playback FPS |

The maximum representable width and height are 65,535 pixels. The FPS field can represent values from 0 to 255, although 0 is invalid.

### 2. Frame data

After the header, frames are stored sequentially until the end of the file.

Each frame has the following structure:

| Size | Type | Description |
|---:|---|---|
| 4 bytes | uint32 | Length of the compressed frame |
| Variable | LZ4 frame | Compressed RGBA pixel data |

The length prefix specifies the size of the compressed data, not the decompressed frame.

After decompression, each frame must contain exactly:

`width × height × 4` bytes.

Each pixel consists of four 8-bit channels:

`R G B A`

Frames are compressed independently, allowing the reader to decompress individual frames without depending on previous frames.

### 3. End of file

MNG does not store a frame count.

Readers continue processing frames until EOF is reached. A frame-count field is therefore unnecessary for determining where the file ends.

### 4. Compression

MNG uses the LZ4 frame format through the Python `lz4.frame` implementation.

Each frame is compressed separately before being written to the file. The compressed length is stored in the frame's 4-byte length prefix.

## Usage

MNG provides two CLI commands.

### Convert media

Convert a video into MNG:

```bash
mng convert input.mp4 output.mng
```

Specify a playback frame rate:

```bash
mng convert input.mp4 output.mng --fps 30
```

Convert MNG into a video:

```bash
mng convert input.mng output.mp4
```

Convert MNG into an image:

```bash
mng convert input.mng output.png
```

Image export extracts the first frame.

### View MNG

Play an MNG file:

```bash
mng view output.mng
```

Playback loops automatically when the end of the file is reached.

## Dependencies

- Python
- Pillow
- Typer
- lz4
- PyAV
- Pygame

PyAV uses FFmpeg functionality for video decoding and encoding. Video output currently uses the `libx264` encoder with the `yuv420p` pixel format.

## Limitations

- Audio is not supported.
- Playback uses a fixed FPS value stored in the header.
- Variable frame rates and per-frame timestamps are not supported.
- All frames must have identical dimensions.
- Image export only extracts the first frame.
- The format currently has no version field or additional metadata.

## Project status

MNG is an experimental project and a learning exercise in binary media formats.

Audio support is a planned addition. The current implementation supports video frames, image export, playback, and LZ4 compression.

If you fork this project, I'd appreciate it if you continued working toward the planned audio support.

## License

See the repository for licensing information.
