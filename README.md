# Parijat Anand — Portfolio

Reporting, business decisions and workflow automation in logistics.

[Visit the portfolio](https://parijat9.github.io/) · [View résumé](https://parijat9.github.io/assets/parijat-anand-resume.pdf)

## The website

![Portfolio homepage with portrait and introduction](assets/portfolio-preview.png)

Six projects covering customer reporting, meeting follow-up, freight billing, shipment issues, capacity planning and data checks. Each explains the challenge, responsibility, approach, decision supported and available evidence.

![Project case studies on the portfolio](assets/portfolio-projects.png)

Screenshots captured from the published website on 20 October 2026.

## Run locally

From the repository root (the folder containing `index.html`), start the local server:

```sh
python -m http.server --bind 127.0.0.1 8000
```

Once the server starts, [open the local portfolio preview](http://127.0.0.1:8000/). No package installation or build step is required. To stop the preview server, press `Ctrl+C` in the terminal where you started it.

- [`index.html`](index.html): content and page structure.
- `style.css` and `story.css`: layout, responsive styles and transitions.
- `app.js` and `story.js`: navigation, motion and project previews.
- [`reports/`](reports/): public demonstration reports.

GitHub Pages publishes the `main` branch. The site supports keyboard navigation, reduced motion and a motion pause control.
