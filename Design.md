# SHEild AI - Design Document

## System Architecture

The system consists of four major components:

1. Mobile Application
2. AI Voice Emotion Detection Module
3. GPS & Route Analysis System
4. Emergency Alert Backend Server

---

## Working Flow

Step 1:
User activates the app while travelling.

Step 2:
The AI model continuously analyzes voice input for stress signals using Speech Emotion Recognition.

Step 3:
If stress level crosses a predefined threshold:
- Emergency mode activates automatically
- GPS location is captured
- Live tracking begins

Step 4:
Alert is sent to trusted contacts with:
- Live location link
- Audio Recording
- Time stamp

---
 
## Technical Stack

Frontend:
- Flutter (Cross-Platform mobile development)

AI Model:
- Speech Emotion Recognition (CNN + LSTM model)

Backend Infrastructure (AWS Cloud)
- AWS Lambda (Serverless alert processing)
- Amazon S3 (Secure emergency audio storage)
- Amazon DynamoDB (User & alert data)
- Amazon SNS (SMS notifications)
- Amazon Location Service (Live tracking)

Maps & Routing:
- Google Maps API

Alert System:
- SMS Gateway API
- Push Notifications

---

## Security & Compliance

- End-to-end encryption
- Role-based authentication
- Secure cloud storage (AWS standards)
- Minimal data retention policy

---

## Future Enhancements

- Smart wearable integration
- Police helpline API integration
- AI-based unsafe zone prediction using crime data
- Crowd-sourced safety rating system.
