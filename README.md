# Bloom — concept app prototype

A responsive, front-end-only prototype based on the Bloom dashboard sketch.

## Included screens
- Overview dashboard and cycle calendar
- Daily symptom check-in (pain scale, flow, symptom selection and notes)
- Medical follow-up log
- Monthly report with descriptive counts from entered demo data
- Educational resource cards with draft content

## Run locally
No installation or build step is required. Open `index.html` in a browser, or serve this folder with any static file server.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Deploy to Render
This is a static website. Push the contents of this folder to a GitHub repository, then in Render choose **New → Static Site**, connect the repository and set:

- Build Command: `echo "Static files ready"`
- Publish Directory: `.`

Render can redeploy the site when you push updates to the connected branch. The included `render.yaml` provides the same static-site configuration for Blueprint deployment.

## Important prototype limitations
- No real account creation or authentication.
- No backend, database, server-side storage or multi-device synchronization.
- Check-ins and results are saved only in the browser's `localStorage` on the current device.
- The initial entries are illustrative demo data, not real patient data.
- No diagnostic model, disease probability, clinical decision support or validated prediction is implemented.
- Educational text is draft placeholder content and must be reviewed by qualified healthcare professionals and supported with appropriate references before publication.
- Do not enter real personal or health information in this prototype.

## Next development steps
1. Validate the user flow with women and healthcare professionals.
2. Define the clinical scope and intended use of each future assessment feature.
3. Review datasets, permissions, labels and suitability for each research question.
4. Design privacy, consent, security and data-governance requirements before collecting real health data.
5. Only then plan a backend, database, authentication and clinically validated models.
