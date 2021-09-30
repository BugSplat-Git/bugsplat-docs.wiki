Welcome to the bugsplat-docs wiki!

Here's a handy script for checking the site for 404s

```sh
linkinator -r https://docs.bugsplat.com --concurrency 1 -s "127.0.0.1:8080|deno.land|discord.com|cloudflare.com" --format JSON > links.json
```
