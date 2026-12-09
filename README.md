# ftp-site

Personal file archive template served by Apache Autoindex. Plain text, no
frameworks, no styling — the raw directory tree over HTTP.

<p align="center">
  <img src="public/pictures/preview.png" alt="Site preview" width="720">
</p>

## Structure

```
public/               site root, served by Apache
  HEADER.html         nav bar + intro, rendered above the listing
  README              footer text (browsing tips, license)
docker-compose.yml    runs httpd:2.4-alpine on port 80
httpd-autoindex.conf  autoindex options (FancyIndexing, charset)
```

## Use it

Switch branches first, then edit content.

1. Copy or clone the template and checkout other branch:

   ```sh
   git clone https://github.com/touero/ftp-site.git
   cd ftp-site
   git checkout -b deploy
   ```

2. Edit `public/HEADER.html` — your name and nav links.
3. Edit `public/README` — browsing tips and license.
4. Drop files into `public/`. Subdirectories become the listing columns.

## Run

```sh
docker compose up -d
```

Open http://localhost. The listing renders `HEADER.html` on top and `README`
at the bottom.

`public/` is bind-mounted into the container, so files you add or edit appear
immediately, no restart. Put the server behind a reverse proxy or firewall if
port 80 must not be exposed directly.

## License

[MIT](./LICENSE)
