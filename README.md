# Coop-3
This project is designed for quality and experimentation. It’s modular, so you can plug in new strategies or scoring metrics easily. It’s perceptually aware, meaning it doesn’t just convert pixels to characters — it evaluates how close the ASCII art feels to the original image.
# 🎨 Terminal Perceptual ASCII Renderer

A modular, perceptually optimized CLI tool that converts images into high‑quality ASCII art directly inside your terminal.

Unlike basic ASCII converters, this renderer integrates:

- **Edge detection** (Sobel filters for contour emphasis)  
- **Floyd–Steinberg dithering** (smooth grayscale tone reproduction)  
- **Multi‑strategy rendering** (edge‑focused, shading‑focused, hybrid, high‑detail, simplified)  
- **Perceptual scoring** (SSIM, edge overlap, noise/density penalties)  
- **Adaptive strategy selection** (auto‑tunes thresholds if quality is low)  
- **Phrase‑driven ASCII generation** (render images using user‑supplied text)  
- **ANSI TrueColor support** (color ASCII directly in terminal)  
- **HTML comparison output** (side‑by‑side original vs ASCII art in browser)

---

## 📦 Project Structure

- **`cli.py`**  
  Entry point for interactive command‑line usage. Presents a menu of rendering modes and orchestrates user input/output.

- **`core.py`**  
  Core image processing utilities:  
  - Load and resize images to terminal dimensions  
  - Compute luminance maps  
  - Apply Sobel edge detection  
  - Floyd–Steinberg dithering  
  - Character density mapping and ANSI color helpers  

- **`strategies.py`**  
  Base rendering strategies:  
  - `strategy_edge_focused`: emphasizes contours with oriented glyphs  
  - `strategy_shading_focused`: tone reproduction with block characters  
  - `strategy_hybrid`: merges edge + shading layers  
  - `strategy_high_detail`: adds punctuation for texture  
  - `strategy_simplified`: lightweight rendering for quick previews  

- **`phrase_strategies.py`**  
  Phrase‑driven rendering: maps luminance and edges to characters from a user‑supplied phrase. Includes shading, edge, hybrid, and readable variants.

- **`evaluator.py`**  
  Perceptual scoring system:  
  - Rasterizes ASCII grids back to luminance  
  - Computes SSIM similarity to original image  
  - Measures edge overlap  
  - Penalizes noise and excessive density  
  - Produces a composite score for candidate comparison  

- **`orchestrator.py`**  
  Strategy orchestration:  
  - Builds analysis maps (luminance, edges, orientation, dither)  
  - Runs multiple strategies in parallel  
  - Evaluates candidates with perceptual metrics  
  - Auto‑selects the best rendering strategy  
  - Provides ANSI conversion for colored terminal output  

---

## 🚀 How To Run

### 1. Install dependencies
```bash
pip install numpy opencv-python pillow tqdm scikit-image colormath


.

🖥 CLI Options

Grayscale ASCII (with dithering)

Color ASCII (ANSI TrueColor)

Multi-layer Blending

Evaluate Perceptual Similarity (SSIM score)

Exit

Auto-select best perceptual rendering

Phrase-driven rendering

⚠ IMPORTANT — ASCII Resolution Depends On Terminal Zoom

ASCII quality depends heavily on your terminal window size and zoom level.

The image is resized using your terminal’s dimensions:

width  = number of terminal columns  
height = number of terminal rows × aspect ratio  

That means:

• Zoomed IN terminal → fewer columns → lower resolution ASCII
• Zoomed OUT terminal → more columns → higher resolution ASCII
• Fullscreen window → maximum detail
• Small window → blocky output

More columns = more character pixels = higher detail.

📐 How To Get Maximum Quality

Maximize your terminal window

Reduce terminal zoom (Ctrl + -)

Use a monospaced font

Prefer dark background

Use fullscreen mode

The same image rendered at 80 columns and 200 columns
will look like two completely different artworks.

Your terminal is literally the canvas resolution.

🎨 Rendering Strategies

Edge Focused
→ Preserves structural outlines using orientation characters.

Shading Focused
→ Uses block characters (░ ▒ ▓ █) for tonal gradients.

Hybrid
→ Combines edge and shading logic.

High Detail
→ Adds punctuation texture in high-variance regions.

Simplified
→ Minimalistic structure extraction.

Auto Mode
→ Runs all strategies → scores them → selects best result.

✍ Phrase Rendering Mode

Render an image using only characters from your custom phrase.

Example:

Enter phrase to render with: HELLO

The system maps brightness levels to characters inside your phrase
while preserving structure where possible.

This creates stylized typography-based ASCII art.

🌈 Color Mode

ANSI TrueColor is supported.

Works best in:
• Windows Terminal
• iTerm2
• VS Code Terminal
• Modern Linux terminals

📊 Perceptual Optimization

Each candidate rendering is scored using:

• SSIM (Structural Similarity Index)
• Edge overlap metric
• Noise penalty
• Density penalty

Final score range: 0.0 – 1.0

Higher score = closer structural match to original image.

🔧 Installation

Install dependencies:

pip install numpy opencv-python pillow scikit-image
🧠 Advanced Tip

If you want fixed resolution independent of terminal size,
modify the image loading function to use:

target_w=200
target_h=120

This decouples ASCII resolution from terminal zoom.

🏁 Final Insight

ASCII art quality is not just about the algorithm.

It depends on:

• Terminal zoom
• Window size
• Font
• DPI
• Line spacing

Your terminal controls the resolution of the artwork.

The renderer adapts to your environment —
so adjust your canvas for best results.
