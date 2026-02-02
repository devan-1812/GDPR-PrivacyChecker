# GDPR Privacy Checker AI Agent

> Enterprise-grade GDPR compliance scanner with hybrid AI detection (Regex + NER + LLM)

## ⚡ Quick Start

**TL;DR - Just want to run it?** See [QUICKSTART.md](QUICKSTART.md)

```bash
# Terminal 1
cd "/Users/Dell/Downloads/Gdpr Combined best" && ./START_BACKEND.sh

# Terminal 2
cd "/Users/Dell/Downloads/Gdpr Combined best" && ./START_FRONTEND.sh

# Browser: http://localhost:5000
```
---

## 🎯 Overview

A complete privacy compliance solution that analyzes text for GDPR violations using a three-tier detection system:
1. **Fast Scan** - Validated regex patterns for explicit PII
2. **NER Analysis** - spaCy entity extraction for contextual data
3. **Deep Scan** - Local LLM inference for implicit privacy risks

**All processing happens locally** - no data leaves your machine.

## ✨ Features

### Backend (FastAPI)
- ✅ Regex-based PII detection (emails, phones, SSN, IBAN, credit cards, passports)
- ✅ Luhn validation for credit cards
- ✅ Format validation for IBANs, VATs, SSNs
- ✅ spaCy NER for person/org/location extraction
- ✅ Special category detection (GDPR Art. 9): health, religion, politics, financial
- ✅ Local Ollama LLM for context analysis
- ✅ Weighted risk scoring
- ✅ PDF text extraction with OCR fallback
- ✅ CORS enabled for frontend integration
  
### Frontend (React + TypeScript)
- ✅ Modern, card-based UI with dark/light mode
- ✅ Text input with character counter
- ✅ File upload (.txt, .json, .csv)
- ✅ Real-time scan results
- ✅ Color-coded risk levels
- ✅ Detailed findings breakdown
- ✅ Actionable recommendations
- ✅ Decision basis & metadata display
- ✅ Error handling & validation
- ✅ Responsive mobile layout

---

## 📋 Prerequisites

- **Python 3.8+** (for backend)
- **Node.js 18+** (for frontend)
- **Ollama** (optional - enables LLM deep scan)
  - Without Ollama: System works with regex+NER only
  - With Ollama: Full deep scan with context analysis
## 📖 Usage

### 1. Text Input Scan

1. Go to the "New Scan" page
2. Paste or type text into the input area
3. Select scan type (Deep recommended)
4. Click "Run Deep GDPR Scan"
5. View results in card-based layout

### 2. File Upload Scan

1. Click "Upload File" button
2. Select a .txt, .json, or .csv file (max 10MB)
3. File content loads into text area
4. Click "Run Deep GDPR Scan"
5. View results

### 3. Understanding Results

#### Risk Levels
- 🟢 **Low** (Score 0-14): Minimal privacy concerns
- 🟡 **Medium** (Score 15-39): Moderate risk, action recommended
- 🔴 **High** (Score 40+): Significant risk, immediate action required

#### Result Cards

**Overall Risk Card**
- Risk level with color coding
- Safety score (0-100)
- Visual progress bar

**PII Detected Card**
- List of personal data types found
- Count for each type
- Icons for easy identification

**Special Category Card**
- GDPR Article 9 sensitive data
- Health, religion, politics, financial
- Requires special protection

**Recommended Actions Card**
- Priority-ranked action items
- Implementation guidance
- GDPR compliance steps

**Implicit Inference Risks Card**
- Re-identification risks
- Data combination patterns
- Contextual privacy concerns

**Decision Basis Card**
- Scan metadata
- Detection methods used
- Rule triggers explanation

---
  
## 🔒 Security & Privacy

- ✅ All processing is local (no external API calls)
- ✅ Ollama runs on localhost only
- ✅ No data storage or logging
- ✅ CORS configured for development
- ✅ Input validation and sanitization
- ✅ File size limits enforced
- ⚠️ CORS should be restricted in production
- ⚠️ Add authentication for production deployment

## 📊 Performance

- **Fast Scan**: ~100ms for typical text (500 words)
- **NER Analysis**: ~200-500ms depending on text length
- **Deep Scan (LLM)**: ~2-10s depending on model and text length
- **Total**: ~3-12s for complete analysis

## 📧 Support

For issues or questions, please refer to:
- `INTEGRATION_GUIDE.md` - Detailed integration documentation
- `TEST_DATA.md` - Test cases and examples
- Backend API: `http://localhost:8000/docs` (FastAPI auto docs)

---

**Status**: ✅ Integration Complete  
**Last Updated**: 2026-02-01  
**Version**: 1.0.0

Built with ❤️ using FastAPI, React, spaCy, and Ollama
