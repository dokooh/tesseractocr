# Tesseract WASM Demo

This is a demo page to test the tesseract-wasm OCR library in the browser.

## Files

- `index.html` - Main demo page with OCR functionality
- `generate-test-image.html` - Helper page to generate a test image
- `test-image.jpg` - Test image for OCR (generate using the helper page)

## Setup

1. **Generate a test image** (optional):
   - Open `generate-test-image.html` in your browser
   - Click "Download Test Image" to save `test-image.jpg`
   - Place the downloaded image in the same directory as `index.html`

2. **Run the demo**:
   - Open `index.html` in your browser
   - Either use the "Use Test Image" button (if you have `test-image.jpg`) or upload your own image
   - Click "Run OCR" to process the image

## Features

- File upload for custom images
- Preview of selected images
- Real-time OCR processing status
- Display of extracted text
- Error handling for missing files or OCR failures

## Requirements

- Modern browser with ES6 module support
- Internet connection (for loading tesseract-wasm from CDN)

## Notes

- The first OCR run may take longer as it downloads the OCR model
- Supported image formats: JPG, PNG, GIF, BMP, WebP
- For best OCR results, use high-contrast images with clear text

## Sample Code

The demo implements the basic tesseract-wasm usage pattern:

```javascript
import { OCRClient } from 'tesseract-wasm';

async function runOCR() {
  const ocr = new OCRClient();
  
  try {
    await ocr.loadModel('eng.traineddata');
    await ocr.loadImage(image);
    const text = await ocr.getText();
    console.log('OCR text:', text);
  } finally {
    ocr.destroy();
  }
}
```

## Troubleshooting

- If the test image doesn't load, make sure `test-image.jpg` is in the same directory
- If OCR fails, check the browser console for error details
- Ensure your browser supports WebAssembly and Web Workers
- Try with different image formats if one doesn't work