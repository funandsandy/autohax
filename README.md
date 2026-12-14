# AutoHax for Wii U (GitHub Pages entry + Cloudflare R2 payloads)

Preferred entry: `https://autohax.dpdns.org/`
GitHub default URL also works: `https://funandsandy.github.io/wiiu/`

GitHub Pages serves only the static entry pages. All native curl downloads
(loader and installer) use `https://ciagent.dpdns.org/wiiu/`.

Why: the `*.github.io` certificate chain ends at ISRG Root X1, which the Wii U
NSSL trust store does not contain. The Cloudflare/GTS chain used by
`ciagent.dpdns.org` is cross-signed to GlobalSign Root CA, which Wii U trusts.

## Layout
- `/` - home page (two buttons)
- `/autohax/exploit.html` - button (1): JsTypeHax UAF -> loads R2 `/wiiu/l`
- `/exploit/Exploit.html` - button (2): enter Aroma

R2 (bucket `ciagent-data`, prefix `wiiu/`):
- `/wiiu/l` - official loader, patched to load `/wiiu/d`
- `/wiiu/d` - AutoHax installer `v3.3.0-r2`, `SERVER_BASE=https://ciagent.dpdns.org/wiiu`
- `/wiiu/files.txt` and `/wiiu/files/*` - Aroma component files

## Notes
- Button (2) is served as plain HTML here. On the NAS nginx it used
  `Content-Encoding: gzip` via `gzip_static`; GitHub Pages cannot set that
  header. If button (2) misbehaves on console, that is the likely cause.
- Do NOT put `sync_to_r2.py` or any R2 credentials in this repository.
