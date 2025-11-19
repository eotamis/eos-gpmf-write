# CLAUDE.md - AI Assistant Guide for GPMF-write

## Project Overview

GPMF-write is a GoPro library for writing GPMF (GoPro Metadata Format / General Purpose Metadata Format) data. GPMF is a Key-Length-Value (KLV) structure optimized for storing high-frequency sensor telemetry within MP4/MOV video files.

This library is designed for developers creating new GPMF data (for parsing existing GPMF data, use [gpmf-parser](https://github.com/gopro/gpmf-parser)).

## Repository Structure

```
eos-gpmf-write/
├── GPMF_writer.c          # Main writer library implementation
├── GPMF_writer.h          # Writer API header
├── GPMF_common.h          # Shared types, enums, and macros
├── GPMF_bitstream.h       # Huffman compression for sensor data
├── threadlock.h           # Cross-platform threading primitives
├── CMakeLists.txt         # Build configuration
├── gpmf-writer.pc.in      # pkg-config template
├── demo/
│   ├── GPMF_demo.c        # Demo application
│   ├── GPMF_parser.c/h    # Parser for verification
│   ├── GPMF_print.c       # Debug output utilities
│   ├── GPMF_mp4writer.c/h # Basic MP4 muxer (demo only)
│   └── GPMF_mp4binaryheaders.h
├── README.md
├── CONTRIBUTING.md
├── AUTHORS.md
├── LICENSE-APACHE
├── LICENSE-MIT
└── LICENSE.txt
```

## Build System

### CMake Build

```bash
# Standard build
mkdir build && cd build
cmake ..
make

# This produces:
# - gpmf-writer (executable demo)
# - libgpmf-writer.so (shared library)
```

### Build Targets

- `GPMF_WRITER_BIN` - Demo executable
- `GPMF_WRITER_LIB` - Shared library (SOVERSION 1)

### Installation Locations

- Headers: `include/gpmf-writer/`
- Binary: `bin/`
- Library: `lib/`
- pkg-config: `lib/pkgconfig/`

## Key Components

### Core API (GPMF_writer.h)

The writer API follows a service-based pattern:

1. **Service Initialization**: `GPMFWriteServiceInit()` returns workspace handle
2. **Stream Management**: Open streams with `GPMFWriteStreamOpen()`
3. **Data Storage**: Store sensor data with `GPMFWriteStreamStore()` or `GPMFWriteStreamStoreStamped()`
4. **Payload Extraction**: Get formatted payload with `GPMFWriteGetPayload()`
5. **Cleanup**: Close streams and service

### Usage Pattern

```c
size_t gpmfhandle = GPMFWriteServiceInit();
size_t stream = GPMFWriteStreamOpen(gpmfhandle, GPMF_CHANNEL_TIMED,
                                    GPMF_DEVICE_ID_CAMERA, "MyDevice",
                                    buffer, buffer_size);

// Store sticky (persistent) metadata
GPMFWriteStreamStore(stream, GPMF_KEY_STREAM_NAME, GPMF_TYPE_STRING_ASCII,
                     strlen(name), 1, name, GPMF_FLAGS_STICKY);

// Store sensor data
GPMFWriteStreamStore(stream, fourcc, type, sample_size, sample_count,
                     data, GPMF_FLAGS_NONE);

// Get payload for MP4 track
GPMFWriteGetPayload(gpmfhandle, GPMF_CHANNEL_TIMED, out_buffer,
                    out_size, &payload, &payload_size);

GPMFWriteStreamClose(stream);
GPMFWriteServiceClose(gpmfhandle);
```

### Important Constants

- **Channels**: `GPMF_CHANNEL_TIMED` (time-varying data), `GPMF_CHANNEL_SETTINGS` (static settings)
- **Device IDs**: `GPMF_DEVICE_ID_CAMERA` (1), `GPMF_DEVICE_ID_PREFORMATTED` (0xFFFFFFFF)
- **Flags**: `GPMF_FLAGS_STICKY`, `GPMF_FLAGS_BIG_ENDIAN`, `GPMF_FLAGS_GROUPED`, `GPMF_FLAGS_STORE_ALL_TIMESTAMPS`

### Data Types (GPMF_SampleType)

| Type | Code | Size | Description |
|------|------|------|-------------|
| `GPMF_TYPE_STRING_ASCII` | 'c' | 1 | ASCII string |
| `GPMF_TYPE_SIGNED_BYTE` | 'b' | 1 | Signed byte |
| `GPMF_TYPE_UNSIGNED_BYTE` | 'B' | 1 | Unsigned byte |
| `GPMF_TYPE_SIGNED_SHORT` | 's' | 2 | 16-bit signed |
| `GPMF_TYPE_UNSIGNED_SHORT` | 'S' | 2 | 16-bit unsigned |
| `GPMF_TYPE_FLOAT` | 'f' | 4 | 32-bit float |
| `GPMF_TYPE_FOURCC` | 'F' | 4 | FourCC tag |
| `GPMF_TYPE_SIGNED_LONG` | 'l' | 4 | 32-bit signed |
| `GPMF_TYPE_UNSIGNED_LONG` | 'L' | 4 | 32-bit unsigned |
| `GPMF_TYPE_DOUBLE` | 'd' | 8 | 64-bit double |
| `GPMF_TYPE_COMPLEX` | '?' | - | Custom structure |

### FourCC Keys (GPMFKey enum)

Standard keys include:
- `GPMF_KEY_DEVICE` (DEVC), `GPMF_KEY_DEVICE_ID` (DVID), `GPMF_KEY_DEVICE_NAME` (DVNM)
- `GPMF_KEY_STREAM` (STRM), `GPMF_KEY_STREAM_NAME` (STNM)
- `GPMF_KEY_SCALE` (SCAL), `GPMF_KEY_SI_UNITS` (SIUN), `GPMF_KEY_UNITS` (UNIT)
- `GPMF_KEY_TYPE` (TYPE), `GPMF_KEY_TIME_STAMP` (STMP)

Create custom keys using `MAKEID()` or `STR2FOURCC()` macros.

## Code Conventions

### Naming
- Functions: `GPMFWrite*` prefix (e.g., `GPMFWriteStreamStore`)
- Types: PascalCase with `_t` or `GPMF_` prefix
- Constants/Macros: SCREAMING_SNAKE_CASE
- FourCC: 4 uppercase ASCII characters

### Structure Packing

Sensor data structures must be byte-packed:

```c
#pragma pack(push)
#pragma pack(1)
typedef struct {
    uint32_t flags;
    uint8_t ID[6];
} sensorData;
#pragma pack(pop)
```

### Platform Support

- Cross-platform threading via `threadlock.h`
- Handles Windows (`_WINDOWS`), POSIX, and camera RTOS (`BUILD_CAMERA_RTOS`)
- Platform-specific string functions wrapped (e.g., `strcpy_s` fallbacks)

### Memory Management

- External buffers preferred over internal allocation
- Pass `NULL` for buffer to use internal memory
- Always check return handles for `0` (failure)
- Track buffer sizes carefully for payload generation

### Error Handling

- Functions return `uint32_t` error codes or `size_t` handles
- Error codes: `GPMF_ERROR_OK` (0), `GPMF_ERROR_DEVICE`, `GPMF_ERROR_MEMORY`, etc.
- Handle value of `0` indicates failure

## Testing

### Demo Application

The demo in `demo/GPMF_demo.c` demonstrates:
- Multiple sensor streams
- Sticky vs regular data
- Timestamped samples
- Payload extraction and MP4 export

```bash
./gpmf-writer output.mov
```

### Verification

Use the included parser (`demo/GPMF_parser.c`) to verify written data:
- `GPMF_Init()` - Initialize parser stream
- `GPMF_Next()` / `GPMF_FindNext()` - Navigate structure
- `GPMF_Validate()` - Check structure validity
- `GPMFWriteIsValidGPMF()` - Writer-side validation

## Development Guidelines

### When Adding New Features

1. Follow existing API patterns (`GPMFWrite*` naming)
2. Support both internal and external buffer allocation
3. Use proper byte-swapping macros (`BYTESWAP16`, `BYTESWAP32`, `BYTESWAP64`)
4. Maintain thread safety with `Lock()`/`Unlock()`
5. Update demo to exercise new functionality

### Common Tasks

**Adding a new sensor type:**
1. Define FourCC using `MAKEID()` or `STR2FOURCC()`
2. Create byte-packed data structure if complex
3. Set up stream with sticky metadata (name, units, scale)
4. Store samples with appropriate flags

**Implementing compression:**
- Use Huffman coding defined in `GPMF_bitstream.h`
- Enable with `GPMF_KEY_QUANTIZE` sticky data
- Type `GPMF_TYPE_COMPRESSED` ('#') for compressed streams

### Code Quality

- All data in GPMF is big-endian (network byte order)
- 32-bit aligned payloads
- Use appropriate type sizes from `GPMFWriteTypeSize()`
- Validate GPMF structure before output

## License

Dual-licensed under Apache 2.0 or MIT (your choice). CLA required for contributions.

## Quick Reference

### Essential Functions

| Function | Purpose |
|----------|---------|
| `GPMFWriteServiceInit()` | Initialize GPMF service |
| `GPMFWriteStreamOpen()` | Open device/sensor stream |
| `GPMFWriteStreamStore()` | Store sensor samples |
| `GPMFWriteStreamStoreStamped()` | Store with precise timestamp |
| `GPMFWriteGetPayload()` | Extract formatted payload |
| `GPMFWriteGetPayloadWindow()` | Extract payload up to timestamp |
| `GPMFWriteStreamClose()` | Close stream |
| `GPMFWriteServiceClose()` | Shutdown service |
| `GPMFWriteIsValidGPMF()` | Validate GPMF structure |

### Macros

| Macro | Usage |
|-------|-------|
| `MAKEID(a,b,c,d)` | Create FourCC from chars |
| `STR2FOURCC(s)` | Create FourCC from string |
| `BYTESWAP16/32/64(a)` | Byte-swap for endianness |
| `GPMF_SAMPLES(a)` | Extract sample count |
| `GPMF_SAMPLE_SIZE(a)` | Extract sample size |
| `GPMF_SAMPLE_TYPE(a)` | Extract type code |

## Tested Platforms

- macOS High Sierra (XCode 8/9)
- Windows 10 (Visual Studio 2015/2017)
- Ubuntu 16.04 (gcc 5.4)
