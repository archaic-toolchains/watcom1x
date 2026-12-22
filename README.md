# Watcom C/C++ 10.5, 10.5a, 10.6 and 11.0

The DOS-era Watcom C/C++ trees from OmniBlade's decomp.me preservation release `wcc10.5`.

Release `2026-11-10` holds the files byte for byte as their upstream served them,
so every sha256 below is the one recompile-toolchains and rebrew pin.

| Asset | Upstream URL | sha256 | Bytes | Pinned by |
|---|---|---|---|---|
| `wcc10.5.tar.gz` | https://github.com/OmniBlade/decomp.me/releases/download/wcc10.5/wcc10.5.tar.gz | `70acc3b4b4729e44c149b53553a3c35aa4070ed34d6790b034273506d5c5b3fb` | 61,776,575 | `watcom-10.5`, `watcom-10.5-cxx` |
| `wcc10.5a.tar.gz` | https://github.com/OmniBlade/decomp.me/releases/download/wcc10.5/wcc10.5a.tar.gz | `fd82fd36594f1f1333d2b8a4b87956c1dfaacd2c9b3535db556bcf482f81adab` | 61,755,170 | `watcom-10.5a`, `watcom-10.5a-cxx` |
| `wcc10.6.tar.gz` | https://github.com/OmniBlade/decomp.me/releases/download/wcc10.5/wcc10.6.tar.gz | `c455edf32dc73f29c2b4e0aa5c6988768809641033ef54700725242711b04e29` | 54,523,142 | `watcom-10.6`, `watcom-10.6-cxx` |
| `wcc11.0.tar.gz` | https://github.com/OmniBlade/decomp.me/releases/download/wcc10.5/wcc11.0.tar.gz | `6ecbf03ad4d71285f5813c34a4f551720eec0dfb09996a7dda7cb591963df325` | 43,187,977 | `watcom-11.0`, `watcom-11.0-cxx` |

Release `10.5-cd` holds the full Watcom C/C++ 10.5 CD.

| Asset | Upstream URL | sha256 | Bytes | Pinned by |
|---|---|---|---|---|
| `watcom-cpp-10.5-cd.7z` | https://dl-alt1.winworldpc.com/Watcom%20CPP%2010.5%20(ISO).7z | `57a0d9ef63e51c9a9ee443664f54e46589019fc43b882997a290fef1076da677` | 244,711,532 | `watcom-10.5-win16` |

## Source & provenance

- Retrieved 2026-11-10 from the upstream URLs above; each file's sha256 matched
  its pin before it was kept.
- Licence: proprietary (Watcom / Sybase). Kept unchanged for preservation and binary-matching work.
- The 10.5 CD was retrieved 2026-12-11 from WinWorld, byte for byte its
  `Watcom CPP 10.5 (ISO).7z`; the sha256 matched its pin. The direct URL
  returned 404 by 2026-12-21.
