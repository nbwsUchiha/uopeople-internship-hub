# UoPeople Internship — 10 Live Websites

Portfolio collection for full-stack practice and the University of the People internship requirement.

Each site is a **separate Git repository** with its own deploy pipeline, Supabase project, and Stripe configuration.

## Local folder (all 10 on your Mac)

```
~/workspace/internship-portfolio/
├── coffee-shop/          → github.com/nbwsUchiha/brew-bean-coffee-shop
├── local-gym/            → github.com/nbwsUchiha/iron-valley-gym-site
├── barber-shop/          → github.com/nbwsUchiha/classic-cuts-barber
├── photography-portfolio/
├── tutoring-website/
├── pet-grooming/
├── event-tickets/
├── car-wash/
├── restaurant-website/
└── lawn-care/
```

This parent folder is **not** a Git repo — it is just a container on your computer.

## Sites

| # | Project | GitHub | Stack |
|---|---------|--------|-------|
| 1 | Brew & Bean Coffee | [brew-bean-coffee-shop](https://github.com/nbwsUchiha/brew-bean-coffee-shop) | Ordering + Stripe |
| 2 | Iron Valley Gym | [iron-valley-gym-site](https://github.com/nbwsUchiha/iron-valley-gym-site) | Memberships |
| 3 | Classic Cuts Barber | [classic-cuts-barber](https://github.com/nbwsUchiha/classic-cuts-barber) | Booking + deposit |
| 4 | Lens & Light Studio | [lens-light-photography](https://github.com/nbwsUchiha/lens-light-photography) | Photo downloads |
| 5 | BrightPath Tutoring | [brightpath-tutoring](https://github.com/nbwsUchiha/brightpath-tutoring) | Session booking |
| 6 | Paws & Polish Grooming | [paws-polish-pet-grooming](https://github.com/nbwsUchiha/paws-polish-pet-grooming) | Pet grooming |
| 7 | CityStage Events | [citystage-event-tickets](https://github.com/nbwsUchiha/citystage-event-tickets) | Event tickets |
| 8 | Sparkle Auto Wash | [sparkle-car-wash](https://github.com/nbwsUchiha/sparkle-car-wash) | Prepaid packages |
| 9 | Harbor Kitchen | [harbor-kitchen-restaurant](https://github.com/nbwsUchiha/harbor-kitchen-restaurant) | Food ordering |
| 10 | GreenEdge Lawn Care | [greenedge-lawn-care](https://github.com/nbwsUchiha/greenedge-lawn-care) | Recurring plans |

## Deploy status

| Site | Live URL | Status |
|------|----------|--------|
| Coffee shop | _pending_ | [DEPLOY.md](https://github.com/nbwsUchiha/brew-bean-coffee-shop/blob/main/DEPLOY.md) |
| Others | _pending_ | Copy coffee shop workflow |

## Shared stack

- Vite + React → Cloudflare Pages
- Cloudflare Workers API
- Supabase (Postgres + Auth)
- Stripe Checkout
- GitHub Actions CI/CD
