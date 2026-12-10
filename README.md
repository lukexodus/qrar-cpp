# qrar-cpp

A C and C++ rewrite of [`qrar`](https://github.com/lukexodus/qrar), a QR-code attendance
recorder for a classroom. Scans student ID cards with a camera, records attendance into an
`.xlsx` file, and generates the QR codes in the first place.

**Status:** a learning project from 2023, kept public as a reference. Not maintained. There
is no test suite and the build targets a Windows/Linux desktop with a webcam.

## What is in here

Three binaries, built by one CMake project:

| Binary | Source | Job |
| --- | --- | --- |
| `qrar` | `main.cpp` | Opens the camera with OpenCV, decodes QR codes, appends attendance to `CCIS_ATTENDANCE.xlsx` |
| `qr-code-generator` | `qr-code-generator.cpp` | Renders a QR code per student for printing on ID cards |
| `students-data` | `students-data.c` | Reads the roster from an `.xlsx` file and writes `students-data.json` |

Files on disk are the database, which is the main lesson of the project: `students-data.json`
holds the roster, `backup.json` is the temporary store for attendance written before it is
flushed to the spreadsheet.

This was a deliberate exercise in doing the same job as the Python version in a language
without a QR or spreadsheet ecosystem to lean on — so the QR encoding and the `.xlsx` writing
are hand-rolled on top of vendored copies of
[`jansson`](https://github.com/akheron/jansson), [`nlohmann/json`](https://github.com/nlohmann/json)
and [`OpenXLSX`](https://github.com/troldal/OpenXLSX).

## Build

```bash
mkdir build && cd build
cmake ..
make
```

Requires a C/C++ toolchain with C++17, CMake 3.10+, **OpenCV** and **zxing-cpp** installed on
the system. `jansson`, `nlohmann/json` and `OpenXLSX` are vendored in this repository and are
built as part of the project.

## Usage

1. Put the roster `.xlsx` in the working directory.
2. Run `students-data` to produce `students-data.json`.
3. Run `qr-code-generator` to produce the printable codes.
4. Run `qrar` and point the camera at a student's ID card.

Do not open the attendance spreadsheet while `qrar` is running; the program holds it open.

## Licence

No licence file is present. Treat the code as reference only until one is added.
