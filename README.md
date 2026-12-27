<table align="right"><tr><td><img width="400" src="docs/demo.gif" alt="Typed text changes from Helvetica to a font made from real handwriting"></td></tr></table>

# My Handwriting Font

I turned my own handwriting into a real font file — using just a marker, a photo, and Claude AI.

## How It Was Built

### Step 1 — Write the letters by hand

I wrote out every letter (A–Z, a–z), numbers (0–9), and symbols using a marker on paper.

![Original handwritten letters](files/the-uploaded-photo.jpg)

### Step 2 — Take a photo

I took a photo of the page and uploaded it.

### Step 3 — Claude converted it into a font

Claude AI analysed the photo, extracted each character, and converted them into a real `.ttf` and `.woff` font file that can be used anywhere.

![Font demo in Word](handwriting-demo.png)

## Font Files

The font files are in the [`files/`](files/) folder:

| File | Format | Use case |
|------|--------|----------|
| `MyHandwriting.ttf` | TrueType | Desktop apps (Word, Figma, etc.) |
| `MyHandwriting.woff` | Web Open Font Format | Websites / CSS |

## How to Use

### On your computer (Word, Figma, etc.)

1. Download `files/MyHandwriting.ttf`
2. Double-click the file and click **Install**
3. The font will appear as **MyHandwriting** in any app

### On a website (CSS)

```css
@font-face {
  font-family: 'MyHandwriting';
  src: url('files/MyHandwriting.woff') format('woff'),
       url('files/MyHandwriting.ttf') format('truetype');
}

body {
  font-family: 'MyHandwriting', cursive;
}
```

## Built With

- Marker + paper (the old-fashioned way)
- A phone camera
- [Claude AI](https://claude.ai) — for extracting glyphs and generating the font file
