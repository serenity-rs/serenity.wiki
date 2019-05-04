This is not required for v0.6.0+, it should just work there.

### Required:
1. Rust Toolchain `stable-gnu`:
    * Install `rustup` here: https://rustup.rs/
    * Install the toolchain: `rustup install stable-gnu`
2. MSYS2 mingw64:
    * Install [MSYS2](https://www.msys2.org/) here:
        * 32-bit: [msys2-i686-latest.exe](http://repo.msys2.org/distrib/msys2-i686-latest.exe)
        * 64-bit: [msys2-x86_64-latest.exe](http://repo.msys2.org/distrib/msys2-x86_64-latest.exe)
3. Serenity v0.5.11+

### Optional:
You can build without these but serenity's examples depend on them residing in your `PATH` environment variable.
* FFMPEG: https://ffmpeg.zeranoe.com/builds/
* youtube-dl: https://rg3.github.io/youtube-dl/download.html

### Acquiring Dependencies:

1. We will require four dependencies:
    * gcc
    * sodium
    * opus
    * clang

2. Let's update `MSYS2`:
    * `pacman -Syuu`
    * Now open `MSYS2 MinGW 32-bit` or `MSYS2 MinGW 64-bit` and use `pacman -Syuu` again to update MinGW.

3. Let's acquire gcc:
    * 32-bit: `pacman -S mingw-w64-i686-gcc`
    * 64-bit: `pacman -S mingw-w64-x86_64-gcc`

5. Let's acquire libclang:
    * 32-bit: `pacman -S mingw32/mingw-w64-i686-clang`
    * 64-bit: `pacman -S mingw64/mingw-w64-x86_64-clang`

6. Let's acquire libsodium:
    * 32-bit: `pacman -S mingw32/mingw-w64-i686-libsodium`
    * 64-bit: `pacman -S mingw64/mingw-w64-x86_64-libsodium`

7. Let's acquire libopus:
    * 32-bit: `pacman -S mingw32/mingw-w64-i686-opusfile`
    * 64-bit: `pacman -S mingw64/mingw-w64-x86_64-opusfile`

8. Add cargo's bin to `PATH`:
    * e.g. via  `export PATH="$PATH:/c/users/user/.cargo/bin"`

9. Head to your crate's root or serenity's `examples/06_voice`:
    * Build via `cargo +stable-gnu build`
