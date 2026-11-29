# LBDFI app links on www.lbdfi.org

The LBDFI app shares links like `https://www.lbdfi.org/open/plan/123`. When
someone taps one, their phone opens the LBDFI app if it is installed, and
otherwise the browser shows `open.html`, which sends them to the store.

For the phone to open the app, www.lbdfi.org must serve two small files that
name the LBDFI app. Upload the three files in this folder to the website.

## What to upload

| File in this folder | Must answer at |
|---|---|
| `.well-known/assetlinks.json` | `https://www.lbdfi.org/.well-known/assetlinks.json` |
| `.well-known/apple-app-site-association` (no file extension) | `https://www.lbdfi.org/.well-known/apple-app-site-association` |
| `open.html` | `https://www.lbdfi.org/open` **and** every address under it, e.g. `https://www.lbdfi.org/open/plan/123` |

Rules the phones check:

- **www.lbdfi.org, not lbdfi.org.** lbdfi.org redirects to www, and the
  phones refuse a redirect when they fetch these files.
- **HTTPS, no redirect, no login**, status 200.
- Both `.well-known` files are sent as `Content-Type: application/json`
  (the Apple one too, although it has no `.json` ending).
- Upload the files byte for byte; do not open and re-save them in WordPress.

## nginx (the site runs WordPress behind nginx)

Copy the files into the site's web root (the folder that holds
`wp-config.php`), keeping the `.well-known` folder, then add this inside the
`server { ... }` block for `www.lbdfi.org`, **above** the WordPress
`location /` block, and reload nginx:

```nginx
# LBDFI app links (Android App Links, iOS Universal Links)
location = /.well-known/assetlinks.json {
    default_type application/json;
    try_files $uri =404;
}
location = /.well-known/apple-app-site-association {
    default_type application/json;
    try_files $uri =404;
}
# Store page for people without the app. Every /open/... address shows it.
location = /open {
    try_files /open.html =404;
}
location ^~ /open/ {
    try_files /open.html =404;
}
```

## Check it worked

```bash
curl -sI https://www.lbdfi.org/.well-known/assetlinks.json
curl -sI https://www.lbdfi.org/.well-known/apple-app-site-association
curl -sI https://www.lbdfi.org/open/plan/test
```

Each should answer `HTTP/2 200` (no `301`/`302`), and the first two
`content-type: application/json`. Google's checker should list the app:
<https://digitalassetlinks.googleapis.com/v1/statements:list?source.web.site=https://www.lbdfi.org&relation=delegate_permission/common.handle_all_urls>

## What is in the files

- **assetlinks.json** (Android): app `com.webuddhist.lbdfi`, with the
  SHA-256 of Google Play's app-signing key (`65:9F:1E:B0…`, Play-installed
  copies) and of the LBDFI upload key (`D7:AD:6C:84…`, copies installed by
  hand for testing).
- **apple-app-site-association** (iPhone): app
  `R523566J54.com.webuddhist.lbdfi`. `R523566J54` is the Apple team the
  LBDFI iPhone app is built under today (WeBuddhist's). If LBDFI moves to its
  own Apple account, its Team ID and possibly its bundle ID change: update
  this line then.
- **open.html**: sends Android phones to LBDFI on Google Play. There is no
  App Store listing yet, so iPhones see "coming soon"; set `APP_STORE_URL`
  near the end of the file once the listing exists.
