# AutoHax for Wii U (GitHub Pages + Cloudflare R2)

Static entry pages + R2-backed payload distribution. The NAS only needs to
keep `files.txt`/`files/` up to date on R2; the boot chain itself is fully static.

## Layout
- `/` - home page (two buttons)
- `/autohax/exploit.html` - button (1): JsTypeHax UAF -> loads `/l`
- `/l` - official loader, patched to load `/d`
- `/d` - AutoHax installer `v3.3.0-r2`, `SERVER_BASE=https://ciagent.dpdns.org/wiiu`
- `/exploit/Exploit.html` - button (2): enter Aroma

The installer fetches `/files.txt` and `/files/*` from
`https://ciagent.dpdns.org/wiiu/` (Cloudflare R2 bucket `ciagent-data`, prefix `wiiu/`).

## Notes
- Button (2) is served as plain HTML here. On the NAS nginx it used
  `Content-Encoding: gzip` via `gzip_static`; GitHub Pages cannot set that
  header. If button (2) misbehaves on console, that is the likely cause.
- Do NOT put `sync_to_r2.py` or any R2 credentials in this repository.
