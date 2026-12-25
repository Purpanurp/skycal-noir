# SkyCal Noir

Monochrome obsidian calorie & macro tracker designed as a single-file iOS Home Screen web app.

## Features
- **Smoked Obsidian Glass & Monochrome Aesthetic** with selectable themes (`Noir`, `Slate`, `Blood`, `Moss`, `Ash`) and atmosphere modes (`Mist+Rain`, `Mist`, `Rain`, `Still`)
- **Editable Profile Avatar & Background Artwork/GIF** uploads saved locally
- **Unified Food Search** combining a built-in 108+ offline food library with live **Open Food Facts** (3M+ products) search
- **Barcode Scanner** using device camera (`getUserMedia` + `BarcodeDetector`), manual UPC/EAN lookup, and Open Food Facts API
- **Mifflin-St Jeor Calorie Calculator** backing dynamic `Cut`, `Maintain`, `Bulk`, and `High Pro` presets
- **AI Calorie Tracker** with built-in offline meal parsing + optional bring-your-own **Gemini API key** (`AQ...`) for live LLM and plate-photo analysis

All logged meals, goals, custom foods, uploaded media, and API keys are stored strictly in your browser's `localStorage`.
