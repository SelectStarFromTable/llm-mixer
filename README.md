# LLM Mixer

An interactive, 100% client-side **Analog Mixing Board Console** for building intuition around how Large Language Models work.

**Live Demo:** [https://selectstarfromtable.github.io/llm-mixer/](https://selectstarfromtable.github.io/llm-mixer/)

Zero build steps, zero API keys, and zero external tracking—just open `index.html` or use the live GitHub Pages site above.

## Interactive Labs

1. **Lab 1 — 2-Knob Backpropagation Mixing Board**
   - Adjust input (`x`), weights (`w₁`, `w₂`), target (`t`), and learning rate (`η`).
   - Inspect live Forward Pass activations and Backward Pass chain-rule gradients.
   - Step manually or toggle **Auto-Step** to watch weights converge (or trigger gradient explosion with a high learning rate) on the live loss curve.
2. **Lab 2 — Softmax & Sampling Controls**
   - Tune **Temperature**, **Top-K**, and **Top-P (Nucleus)** on a candidate next-token distribution (`"The cat sat on the ___"`).
   - Compare raw softmax probabilities against renormalized active nucleus probabilities, and click **Sample Next Token** to draw live completions.
3. **Lab 3 — Architecture Reference & Mental Models**
   - Toggle **Inference vs. Training** weight states.
   - Explore **Embeddings** as a GPS coordinate map (`O(V · d)` vs. `O(V²)`).
   - Visualize **KV Caching** savings (`O(T)` vs. `O(T²)`) with an interactive sequence-length slider.
   - Compare **Full Fine-Tuning**, **LoRA**, **RAG**, and **Model Merging**, plus a 6-milestone AI architecture timeline.

## Local Preview

Open `index.html` directly in any modern browser, or serve locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Push this repository to GitHub on the `main` branch.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

## License

MIT License — see [LICENSE](LICENSE).
