# Kaleb Matthews · Portfolio

A one-page portfolio of the products I've designed and built as a senior full-stack engineer: an offline-first check-in kiosk fleet, a no-code form engine, a church platform covering mobile, web and data, and the pipelines behind it.

![Portfolio hero](docs/hero.png)

## What's inside

- **Check-in kiosk platform:** Flutter kiosk and SvelteKit web station, offline queue, fleet operations and a live monitor.
- **Church platform:** a React Native app, React/Next.js and SvelteKit sites on Storyblok, and a dynamic form engine.
- **Data & orchestration:** Dagster pipelines, Twilio/SendGrid messaging, Elasticsearch and BigQuery.
- **Experience, skills and contact.**

## Screenshots

<details>
<summary>Full page</summary>

![Full page](docs/full-page.png)

</details>

<p>
  <img src="docs/mobile.png" alt="Mobile layout" width="320">
</p>

The product screenshots in `img/` come from the check-in web station running against **fictional demo data**. No real member information appears anywhere.

## Run it

It's a single static `index.html` with no build step. Open it in a browser, or serve the folder with any static host (GitHub Pages works as is).

```sh
npx serve .
```

## Stack

Plain HTML and CSS, the [Geist](https://vercel.com/font) typeface, and a native `<dialog>` for the screenshot lightbox. No frameworks and no JavaScript dependencies.
