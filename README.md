# Der Ernährungs-Teller

An interactive **nutrition learning game for kids & families**: build a full day of meals from **196 dishes** or assemble your own custom meals in the **45-ingredient meal builder** (*Baukasten*), and watch energy (kJ), carbohydrates, protein, fat, fiber, Vitamin C, and salt update in real time — complete with a 0–100 daily balance score and smart swap hints.

**Live Demo:**
- **Der Ernährungs-Teller:** https://sturmju.github.io/ernaehrungs-teller/
- **Making-of & Design Log (German):** https://sturmju.github.io/ernaehrungs-teller/entstehung.html

> **Language note:** The app UI and making-of log are in **German**.

## Backstory

Started in July 2026 as a printable board game to help kids explore balanced nutrition playfully, and evolved within days into an interactive browser app. A deliberate design decision during development was **never to generate nutrition values with an LLM** (which tends to hallucinate plausible-sounding numbers) — instead, the custom meal builder uses deterministic real nutritional data extracted offline from the **Swiss Food Composition Database (BLV)**.

## Highlights

- **196 dishes across 7 meal categories** (breakfast, snacks, lunch, afternoon, dinner, drinks, treats) + **umlaut-tolerant cross-category search**.
- **🧩 Custom Meal Builder (*Baukasten*):** Combine 45 base ingredients (bread, butter, cheese, pasta, vegetables, fruits, etc.) with real per-portion values from the Swiss Food Composition Database (BLV).
- **Real-time nutrition bars & 0–100 score:** Acceptable (outer) and optimal (inner) target ranges for carbs, protein, fat, fiber, Vitamin C, salt, and total energy (kJ).
- **Portion toggle (`½` / `1×` / `2×`):** Adjust portion sizes on any selected dish and see the impact immediately.
- **Smart 💡 Hint Engine:** Suggests concrete swaps, additions, or removals to move your day closer to a 100/100 nutrition score (while avoiding junk-food recommendations).
- **Offline PWA & zero tracking:** Pure single-file HTML/CSS/JS, runs completely client-side.

## Running Locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/ in your browser.

## Author, Data Sources & License

- **Author:** Jürgen Sturm — https://jsturm.de/
- **Source Code License:** MIT — see [`LICENSE`](LICENSE).
- **Ingredient Data:** Derived from the [Swiss Food Composition Database (BLV)](https://naehrwertdaten.ch/).
