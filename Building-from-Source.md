<html><head></head><body><h1>Building from Source</h1>
<h2>Prerequisites</h2>
<p>Install <a href="https://devkitpro.org/wiki/Getting_Started">devkitPro</a> with 3DS support, then install the required libraries via devkitPro's package manager:</p>
<pre><code class="language-bash">dkp-pacman -S 3ds-dev
dkp-pacman -S 3ds-mpg123 3ds-libid3tag 3ds-libjpeg-turbo 3ds-libpng
</code></pre>
<p>Make sure <code>devkitARM</code> and the <code>DEVKITPRO</code> environment variable are set correctly. Add to your shell config if needed:</p>
<pre><code class="language-bash">export DEVKITPRO=/opt/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM
export PATH=$DEVKITPRO/tools/bin:$PATH
</code></pre>
<h2>Clone the Repository</h2>
<pre><code class="language-bash">git clone https://github.com/veylo-3DS/Tunez-3DS.git
cd Tunez-3DS
</code></pre>
<h2>Build</h2>
<p>To build the <code>.cia</code> file:</p>
<pre><code class="language-bash">make cia NO_SMDH=1
</code></pre>
<p>If you run into issues with a stale build, clear the build directory first:</p>
<pre><code class="language-bash">rm -rf build/
make cia NO_SMDH=1
</code></pre>
<p>The output file will be <code>Tunez3DS.cia</code> in the project root.</p>
<h2>Project Structure</h2>
<pre><code>Tunez-3DS/
├── source/
│   └── main.c        # Main application source
├── banner.png         # CIA banner image (256x128)
├── icon.png           # CIA icon image (48x48)
├── silent.wav         # Silent audio for CIA banner
└── Makefile
</code></pre>
<h2>Dependencies</h2>

Library | Purpose
-- | --
libmpg123 | MP3 decoding
libid3tag | ID3 tag parsing (title, artist, album art)
libjpeg-turbo | JPEG album art decoding
libpng | PNG album art decoding
citro2d / citro3d | 2D/3D rendering on 3DS

</body></html># Building from Source

## Prerequisites

Install [[devkitPro](https://devkitpro.org/wiki/Getting_Started)] with 3DS support, then install the required libraries via devkitPro's package manager:

```bash
dkp-pacman -S 3ds-dev
dkp-pacman -S 3ds-mpg123 3ds-libid3tag 3ds-libjpeg-turbo 3ds-libpng
```

Make sure `devkitARM` and the `DEVKITPRO` environment variable are set correctly. Add to your shell config if needed:

```bash
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=$DEVKITPRO/devkitARM
export PATH=$DEVKITPRO/tools/bin:$PATH
```

## Clone the Repository

```bash
git clone https://github.com/veylo-3DS/Tunez-3DS.git
cd Tunez-3DS
```

## Build

To build the `.cia` file:

```bash
make cia NO_SMDH=1
```

If you run into issues with a stale build, clear the build directory first:

```bash
rm -rf build/
make cia NO_SMDH=1
```

The output file will be `Tunez3DS.cia` in the project root.

## Project Structure

```
Tunez-3DS/
├── source/
│   └── main.c        # Main application source
├── banner.png         # CIA banner image (256x128)
├── icon.png           # CIA icon image (48x48)
├── silent.wav         # Silent audio for CIA banner
└── Makefile
```

## Dependencies

| Library | Purpose |
|---------|---------|
| `libmpg123` | MP3 decoding |
| `libid3tag` | ID3 tag parsing (title, artist, album art) |
| `libjpeg-turbo` | JPEG album art decoding |
| `libpng` | PNG album art decoding |
| `citro2d` / `citro3d` | 2D/3D rendering on 3DS |