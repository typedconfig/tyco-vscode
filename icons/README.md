# Icon Placeholder

For now, create a simple 128x128 PNG icon for the Tyco extension.

You can generate one with your preferred tool or use a service like:
- https://www.canva.com
- https://www.figma.com
- Or create programmatically

Suggested design:
- Square icon with rounded corners
- Use Tyco brand colors
- Include "T" or "tyco" text
- Keep it simple and recognizable

Save as `tyco-icon.png` in this directory (128x128 or 256x256 pixels).

Alternatively, if you have ImageMagick installed:

```bash
convert -size 128x128 xc:'#4A90E2' \
  -gravity center -pointsize 72 -fill white \
  -annotate +0+0 'T' \
  tyco-icon.png
```
