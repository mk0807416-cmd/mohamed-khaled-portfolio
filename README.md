# Mohamed Khaled — Portfolio (React + Vite)

## Run
Install Node.js 20 LTS or newer, then: `npm install`, `npm run dev`. Production build: `npm run build` (output in `dist/`).

## Personalize
Everything is in `src/data.js`: photo, email, LinkedIn, GitHub, project screenshots and repo links, certificates.
Images go in `public/` (e.g. `public/profile.jpg`, then `photo: '/profile.jpg'`).

## GitHub
Create an empty repository on github.com, then in the project folder:

    git init
    git add .
    git commit -m "Portfolio website"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/portfolio.git
    git push -u origin main

## Vercel (free Hobby plan)
Sign in at vercel.com with GitHub → Add New → Project → import the repo. Preset: Vite, build `npm run build`, output `dist` → Deploy.
The Hobby plan is for personal, non-commercial use; check Vercel's terms before using the site to sell services.
