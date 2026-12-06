# Portofoliu: Ion

Site de portofoliu pentru web design și dezvoltare: lucrări (Gram, Blog de psihoterapie, Popasul Ciutei, Via Codrului, Observatoriu) cu studii de caz, servicii, proces și contact.

- Pagină statică: HTML, CSS și JavaScript, cu animații în GSAP (ScrollTrigger) și derulare lină cu Lenis.
- Publicat pe Cloudflare Workers (static assets): https://portofoliu.ionblg.workers.dev

## Publicare

```
npx wrangler deploy
```

Conținutul site-ului e în `public/` (pagina `index.html` și pozele din `public/images/`). Pagina e generată din sursele din `Portofoliul/work/scena/`.
