# Multimodal Input Matrix & Preflight Rules

Use the [wan 4.0 ai video generator](https://wan40.org/) workspace to run all five Wan 3.0 input pipelines with free client-side preflight validation:

1. **Text to Video:** Up to 20,000-character structured prompts; test rules first in the [free Prompt Generator](https://wan40.org/prompt-generator).
2. **Image & Keyframe Animation:** Single image or pinned `first_frame` + `last_frame` (`FLF2V`) in the [image-to-video studio](https://wan40.org/image-to-video).
3. **20-Asset Omni-Reference:** Up to 10 images, 5 videos (<=15s total), and 5 audio clips (<=15s total) with Appearance Lock via [reference-to-video](https://wan40.org/reference-to-video).
4. **Document to Video:** Up to 100 MB / 50 pages (`PDF`, `PPTX`, `DOCX`, `XLSX`) via [document-to-video](https://wan40.org/document-to-video).
5. **Public Web URL to Video:** Login-free URL ingestion with 20 free preflight checks per hour.

> **Mutual Exclusion:** `first_frame` / `last_frame` cannot be combined with `reference_*`, `file`, or `link` in the same job.
