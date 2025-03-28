# Image Scoring

The quality of the generated images is evaluated using one or more scoring models. The final score guides the optimization process.

## Configuration (`config.yaml`)

*(Keep the existing explanation of the scorer settings)*

*   `scorer_method`: List of scorer identifiers...
*   `scorer_average_type`: How scores from *different* scorers...
*   `scorer_weight`: (Optional) Assign weights...
*   `scorer_default_device`: `cpu` or `cuda`.
*   `scorer_device`: (Optional) Override the device...
*   `scorer_alt_location`: (Optional) Specify custom paths...
*   `scorer_print_individual`: If `True`, shows the score...

## Scorer Categories & Descriptions

*   **Prompt-Image Alignment (PIA):** Measure how well the image matches the text prompt.
    *   `clip`: Uses OpenAI's CLIP model (ViT-L/14). General purpose, widely used.
    *   `blip`: Uses Salesforce's BLIP model. Often good at capturing finer details described in the prompt.
*   **Aesthetic Quality:** Measure the general visual appeal or predicted human preference, often independent of the prompt.
    *   `laion`: Based on the LAION Aesthetic dataset predictor. A common baseline for general aesthetics.
    *   `chad`: Originally trained by Discord users on preferred generations. Can be opinionated but often aligns with popular styles.
*   **Hybrid (PIA + Aesthetic):** Aim to capture both prompt alignment and visual appeal.
    *   `imagereward`: Trained by THUDM to predict human preferences based on prompt-image pairs.
    *   `hpsv21`: Human Preference Score v2.1. Another model trained to predict human preference rankings.
    *   `pick`: Based on the Pick-a-Pic dataset and model, trained on human choices between images generated from the same prompt.
*   **Anime/Illustration Focused:** Specifically trained or tuned for anime, manga, or illustrated styles.
    *   `cityaes`: CityAesthetics model (Anime variant v1.8). Often very effective for anime styles and good at identifying generation artifacts. **(recommended)**
    *   `aestheticv25`: Based on the improved LAION predictor v2.5. (from Euge)
    *   `shadowv2`: Aesthetic predictor from the "shadow" model series.
    *   `cafe`: Aesthetic predictor from the "cafe" model series.
    *   `wdaes`: Aesthetic predictor from the Waifu Diffusion project.
*   **Misc:**
    *   `manual`: Enables interactive scoring via the console. The user is prompted to enter a score (0-10) for each generated image.
    *   `noai`: Attempts to classify if an image is AI-generated vs. real. *(Experimental, results may vary)*.
    *   `iqa`: Image Quality Assessment metrics (e.g., BRISQUE, NIQE). *(Currently Not Implemented)*.

## Scorer Setup Recommendations

*   **Balanced Start (Whitewipe's Setup):** `[laion, chad, clip, blip, imagereward]` with `scorer_weight`: `{laion: 0.5, chad: 0.5, clip: 1, blip: 1, imagereward: 1}`. This provides a mix of general aesthetic, prompt alignment, and human preference signals.
*   **Anime Focus (Imi's Recommendation):** Include `cityaes` with a potentially higher weight if optimizing specifically for anime styles. Consider combining it with a PIA scorer like `clip` or `blip`.

**General Tips:**

*   **Choose scorers relevant to your goal.** If merging anime models, prioritize anime-focused scorers. If aiming for photorealism matching a complex prompt, prioritize PIA scorers.
*   **Start with fewer scorers** (1-3) to understand their individual impact before combining many.
*   **Adjust weights** in `scorer_weight` to emphasize scorers that best reflect your desired outcome.
*   **Use `manual` scoring** for a few iterations initially to get a feel for the model's output and provide direct feedback, even if you switch to automatic later.