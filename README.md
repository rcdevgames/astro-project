# astro-web-based

Web project built with [Astro](https://astro.build) + [Tailwind CSS v4](https://tailwindcss.com) + PWA support.

## Stack

- **Astro 7** — static site framework
- **Tailwind CSS v4** — utility-first styling via `@tailwindcss/vite`
- **PWA** — service worker + manifest via `@vite-pwa/astro`
- **Bun** — package manager & runtime

## Development

```sh
bun install       # install dependencies
bun run dev       # dev server at http://localhost:4321
```

## Production

```sh
bun run build     # output to ./dist/
bun run preview   # preview prod build locally
```

Deploy the `./dist/` folder to any static host (Nginx, Vercel, Netlify, Cloudflare Pages, etc).

**Nginx example:**
```nginx
server {
    listen 80;
    root /var/www/astro-web-based/dist;
    index index.html;
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

## License

MIT © 2025
