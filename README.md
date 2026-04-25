# Hinglish Speech Processing Pipeline

## Author
Nikshiptha (B22CS050)

## Overview
This project implements an end-to-end speech processing system for Hinglish (Hindi + English) audio. The system processes lecture audio through multiple stages including language identification, transcription, phonetic conversion, translation, and alignment. The focus of this assignment was to build a complete working pipeline using simplified methods due to limited data.

## Pipeline
Audio → LID → STT → IPA → Translation → Voice → DTW → Output

## Components

### Audio Preprocessing
- Converted audio to 16 kHz sampling rate and mono channel
- Framed using 25 ms window and 10 ms hop

### Language Identification (LID)
- Features: MFCC (13 coefficients)
- Model: Logistic Regression
- Used pseudo-labels due to lack of Hinglish dataset
- Evaluated using confusion matrix and F1 score

### Speech-to-Text (STT)
- Model: Whisper (HuggingFace)
- Audio split into chunks for better transcription

### Constrained Decoding
Bias added to important keywords using:
z̃ₜ = zₜ + λ · 1(t ∈ K)
Improves recognition of words like signal, system, processing

### IPA Conversion
- Rule-based mapping
- Example: signal → ˈsɪɡnəl, digital → ˈdɪdʒɪtəl

### Translation
- Dictionary-based approach
- Example: signal → sanket, system → tantra

### Voice Processing
- Used recorded voice sample (~60 seconds)
- Extracted MFCC features

### DTW Alignment
- Used Dynamic Time Warping
- Reduced data for faster computation
- Result: DTW Distance ≈ 257801.88

### Anti-Spoofing
- Energy-based detection
- High energy → real speech
- Low energy → possible spoof

## Results
- LID: Basic classification achieved
- STT: Partial Hinglish transcription
- IPA: Rule-based output
- Translation: Limited vocabulary mapping
- DTW: Successful alignment

## Repository Structure
speech-processing-assignment/
├── outputs/
│   └── final_output.wav
├── notepad.ipynb
├── SU_Report2.pdf
├── requirements.txt
└── README.md

## Limitations
- No real Hinglish labeled dataset
- Whisper struggles with noisy lecture audio
- IPA mapping is incomplete
- Translation is limited
- Voice cloning simplified

## Conclusion
This project successfully demonstrates a complete speech processing pipeline. All required modules were implemented and integrated under practical constraints.

## Repository Link
https://github.com/nikshipthasonajoke/speech-processing-assignment
