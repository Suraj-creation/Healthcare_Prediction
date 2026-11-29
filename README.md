<p align="center">
  <img src="docs/readme/project-art.webp" alt="Prototype interview case organizing symptom descriptions" width="220">
</p>

<h1 align="center">Healthcare AI Assistant Prototype</h1>

<p align="center"><strong>Explore how a guided interface can organize a user’s symptom descriptions and explain an output.</strong></p>

A browser prototype with symptom-entry, results, general information, and profile screens. Its JavaScript combines a symptom interface with a Gemini integration. The repository documents a software experiment, with no clinical validation established in its materials.

## Explore the interface

The [prototype](https://healthcare-prediction.vercel.app) begins at the symptom-entry screen. The [results](results.html), [recommendations](recommendations.html), and [profile](profile.html) files show the remaining views. Use fictional inputs for demonstration.

## Run the static pages

Serve the repository root and open `http://localhost:8000`.

```sh
python -m http.server 8000
```

[main.js](main.js) implements the browser logic. The [integration notes](GEMINI_AI_INTEGRATION.md) document the optional provider-based path. Keep credentials and real health records out of the browser demo.

## Author

**Author** [Suraj Kumar](https://github.com/Suraj-creation), as documented in the [project summary](PROJECT_SUMMARY.md).
