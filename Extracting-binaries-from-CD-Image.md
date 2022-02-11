The below assumes you have dumped your ESA game to `esa.bin` with an sha1 hash of `958a9f1a2cd15c9b7b0e67338d4070c493054c28`. See [redump](http://redump.org/disc/822/).

Using a `esa.cue` with the following contents:
```
FILE "esa.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

Convert to `esa.iso` via `bchunk`
```
bchunk esa.bin esa.cue esa.iso
```
Mount `esa.iso`
```
mkdir -p esa/
sudo mount -t iso9660 esa.iso01.iso esa/ -o loop
```
Copy required files to current directory
```
cp esa/esa.dat esa/pt.dat esa/sles_018.71 .
```

