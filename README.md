# Qwen-SVG Notes

![Qwen-SVG: Everything in Pure Code](ced2a4c5cab884e9347af86be762beb2.png)

A short summary of Qwen-SVG, based on the official announcement by Qwen (@Alibaba_Qwen), December 10, 2026.

## Background

Multimodal alignment is hard because pixels and waveforms stay implicit and difficult to read.

## Approach

Qwen-SVG writes them as code:

- Shapes are written as `<path>` elements.
- Text is written as `<text>` elements.
- Motion is written as `transform`.
- Audio is encoded as `<cosine>` coefficients and decoded directly in the browser.

Images, video and voice therefore share one representation that is readable, editable and executable.

## Resources

- Homepage: https://qwen.ai/blog?id=qwen-svg&show-html=home
- Paper: https://github.com/QwenLM/Qwen-SVG/blob/main/Qwen-SVG-tech-report.pdf
- GitHub: https://github.com/QwenLM/Qwen-SVG
- Blog: https://qwen.ai/blog?id=qwen-svg

## Source

Original announcement: https://x.com/Alibaba_Qwen/status/2130971078004724007

Image: Qwen official announcement. This repository is an unofficial summary. All credit goes to the Qwen team.
