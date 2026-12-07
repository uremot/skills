# Install `uremot` 1.3.16

The client release these skills were published with, pinned by version and by each binary's SHA-256. Pick the
machine's platform (`uname -s` and `uname -m`), show the person the block, and run it only once they say yes. It puts
one file in `~/.uremot/bin`, and only when the checksum matches: on a mismatch the download is not the reviewed release,
so stop and tell the person.

## Linux, x86_64

```sh
d=$(mktemp -d) && curl -fsSLo "$d/uremot" https://releases.uremot.com/client/releases/v1.3.16/uremot-1.3.16-linux-x86_64 &&
  echo "faaa8dc595db86df7ba1b220df7caaad7627c984e374ee329c935cefb3bc437f  $d/uremot" | sha256sum -c - &&
  mkdir -p ~/.uremot/bin && cp "$d/uremot" ~/.uremot/bin/uremot && chmod 0755 ~/.uremot/bin/uremot
```

## Linux, aarch64 (arm64)

```sh
d=$(mktemp -d) && curl -fsSLo "$d/uremot" https://releases.uremot.com/client/releases/v1.3.16/uremot-1.3.16-linux-aarch64 &&
  echo "6a61adc6abd6bee26e812a3a5f1a044d0caaffeb500be093238c89a63f2983ca  $d/uremot" | sha256sum -c - &&
  mkdir -p ~/.uremot/bin && cp "$d/uremot" ~/.uremot/bin/uremot && chmod 0755 ~/.uremot/bin/uremot
```

## macOS, Intel or Apple silicon

```sh
d=$(mktemp -d) && curl -fsSLo "$d/uremot" https://releases.uremot.com/client/releases/v1.3.16/uremot-1.3.16-darwin-universal &&
  echo "97f74619978ceac7db060369d65accf269700318fcefe88175d29303d8352c82  $d/uremot" | shasum -a 256 -c - &&
  mkdir -p ~/.uremot/bin && cp "$d/uremot" ~/.uremot/bin/uremot && chmod 0755 ~/.uremot/bin/uremot
```

## Windows, x86_64, in Git Bash

```sh
d=$(mktemp -d) && curl -fsSLo "$d/uremot.exe" https://releases.uremot.com/client/releases/v1.3.16/uremot-1.3.16-windows-x86_64.exe &&
  echo "609b0479f718149dc8e3b3392d6bd6d844298e23d3c0861facb457723134ff62  $d/uremot.exe" | sha256sum -c - &&
  mkdir -p ~/.uremot/bin && cp "$d/uremot.exe" ~/.uremot/bin/uremot.exe && chmod 0755 ~/.uremot/bin/uremot.exe
```

Then `~/.uremot/bin/uremot --version` answers `1.3.16`. `uremot update` keeps it current and checks each newer
release's signature.
