# AutoHax for Wii U (static entry + Aliyun container payloads)

Entry: `https://autohax.dpdns.org/`
Hosted on GitHub Pages (CNAME). The static site serves only the entry pages;
all native curl downloads (loader, installer, Aroma files) come from the
Aliyun container at `http://8.148.155.19:8088`.

## Boot chain
- `/` - home page (two buttons)
- `/autohax/exploit.html` - button (1): JsTypeHax UAF, loads loader from
  `http://8.148.155.19:8088/payload/loader.elf`
- `/exploit/Exploit.html` - button (2): enter Aroma
- Aliyun container: loader -> `/d` (AutoHax v3.2.1,
  `SERVER_BASE=http://8.148.155.19:8088`) -> `/files.txt` + `/files/*`

## Why HTTP + IP
HTTP on an IP:port is the chain originally verified on real hardware. It also
avoids the certificate issue: `*.github.io` ends at ISRG Root X1 which the
Wii U NSSL trust store lacks. Cloudflare R2 was briefly used but its
cross-border link was slow (AMS node, TTFB 1s+), so it is no longer used.

## Notes
- Button (2) is served as plain HTML here. If it misbehaves on console, the
  gzip header is the likely cause.
- No credentials or sync scripts are stored in this repository.
