# ClearForm AI

Understand any document. In any language. Without the confusion.

## Features
- PDF and TXT upload (up to 10 MB; text extraction for PDFs)
- Paste text directly
- AI overview with key points, action items, and explicit deadlines
- Plain-language simplification
- Translation/explanation in English, Urdu, Arabic, Spanish, French, and Hindi
- Ask questions grounded in the supplied document
- Responsive React interface

## Requirements
- Node.js 18+
- A Gemini API key

## Run locally
1. Extract this folder.
2. Open a terminal in the project folder.
3. Install dependencies:
   ```bash
   npm install
   ```
4. Create `.env` from `.env.example` and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_key
   GEMINI_MODEL=gemini-2.0-flash
   PORT=3001
   ```
5. Start the app:
   ```bash
   npm run dev
   ```
6. Open http://localhost:5173

## Production build
```bash
npm run build
npm start
```
The Express server serves the `dist` folder and the `/api` endpoints. Deploy as a Node web service that supports both static frontend assets and API routes. For a split Vercel deployment, configure an Express-compatible serverless function or deploy the server separately and set the frontend API base URL accordingly.

## Privacy and safety
- Uploaded files are held in memory and are not written to disk by this app.
- Extracted text is sent to Google's Gemini API when you request analysis. Review Google's API terms and privacy settings before using sensitive documents.
- The app does not save document content in a database.
- AI output can be wrong. Verify dates, amounts, obligations, and important decisions against the original document. This is not legal, medical, immigration, or financial advice.
- Scanned/image-only PDFs are not OCR'd in this MVP; use a text-based PDF or paste extracted text.

## Hackathon demo
Try the built-in Scholarship letter, Rental agreement, and Job offer samples. These make it possible to demo the workflow without uploading private documents.
