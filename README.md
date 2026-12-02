# JobListings

> Job listings with filtering - browse 10 jobs and filter by role, level, languages and tools - a Frontend Mentor challenge built with Angular 10 and TypeScript.

![Angular](https://img.shields.io/badge/Angular-10.1.6-DD0031)
![TypeScript](https://img.shields.io/badge/TypeScript-4.0.2-3178C6)
![Platform](https://img.shields.io/badge/Platform-Web-0175C2)

## What is it?

Built as a Frontend Mentor challenge solution: a job board that lists 10 jobs and lets the user filter them by role, level, languages and tools, and clear all filters. All data is local - there is no backend or API.

## Features

- Job list: 10 jobs (from Photosnap through The Air Filter Company) with company, role, level, languages and tools
- Filter by role, level, languages and tools - click any tag on a job card to add it as a filter
- AND logic: a job is shown only if it matches every selected filter
- Remove individual filters, or clear them all at once
- No filter selected shows all jobs

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Angular 10.1.6 (CLI 10.1.7, build-angular 0.1002.0) |
| Language | TypeScript 4.0.2 |
| Reactive | RxJS 6.6.0, zone.js 0.10.2, tslib 2.0.0 |
| Testing | Karma 5.0.0, Jasmine 3.6.0, Protractor 7.0.0 (e2e) |
| Linting | TSLint 6.1.0 + codelyzer 6.0.0 |

## Getting started

```bash
git clone https://github.com/MuhammadGamalHamam/JobListings.git
cd JobListings
npm install
ng serve
```

## Project structure

```
src/app/app.component.ts   # Single component (70 lines) - filter state + logic
src/app/app.module.ts      # Declares only AppComponent, no providers
src/assets/data.ts         # 10 jobs, exported as jobsJson
src/index.html             # <app-root> entry
angular.json               # AOT on, budgets set
e2e/                       # Protractor end-to-end tests
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
