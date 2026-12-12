# Quiz Station

Quiz Station is a React learning project for browsing programming-topic quizzes, answering multiple-choice questions, and comparing quiz sizes in a chart.

> **Status:** Historical demo. The deployed site is reachable, but its external quiz API now returns `404`, so the home page currently renders an error instead of quiz data.

## What is implemented

- Quiz-topic cards loaded from the Programming Hero quiz API
- Routed question views for each quiz
- Toast feedback for selected answers and an answer-reveal control
- A responsive Recharts line chart of question totals
- A static React Q&A page
- Tailwind CSS utility styling and a single-page-app redirect rule

## Application flow

`src/App.js` defines the home, quiz, blog, and statistics routes. The home and statistics routes request the external quiz collection, while a quiz route requests its question set. `Option`, `Question`, and `Questions` render the interaction and feedback UI.

## Technology

- React 18 and Create React App
- React Router 6
- Tailwind CSS and PostCSS
- React Toastify
- Recharts

## Package scripts

The checked-in `package.json` defines these scripts:

```bash
npm start
npm run build
npm test
```

The tracked test is still the default Create React App sample and does not match the current interface; it should not be treated as a passing project test.

## Data dependency

The app depends on `https://openapi.programming-hero.com/api/quiz`. That endpoint returned `404` during the latest audit, which breaks the data-backed screens until the API is replaced or restored.

## Deployment

A deployment is reachable at <https://quiz-station.netlify.app/>, and `public/_redirects` contains the SPA fallback used by Netlify. No deployment workflow is stored in this repository.

## Repository notes

This repository contains no declared license and no GitHub Actions workflow. It is best treated as a learning/demo project rather than an actively maintained service.
