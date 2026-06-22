# Adaptive Engine Demo Code

This folder contains a runnable prototype of the Abhyāsa adaptive worksheet engine.

## What it does

1. Loads 30 mock students, 60 labelled questions, and one corrected exam.
2. Computes each student’s weak topics from right/wrong/partial responses.
3. Lets a teacher auto-pick or manually select questions from the vault.
4. Sends the assignment to an operator who can generate a printable PDF worksheet.
5. Gives the principal a school-level overview of class health.

## Files

| Path | Purpose |
|------|---------|
| `lib/abhyasa-engine/types.ts` | Shared TypeScript types |
| `lib/abhyasa-engine/mock-data.ts` | Sample students, questions, and exam results |
| `lib/abhyasa-engine/diagnostics.ts` | Computes weak topics and mastery levels |
| `lib/abhyasa-engine/selector.ts` | Picks next questions from the vault |
| `lib/abhyasa-engine/format-worksheet.ts` | Builds payload for PDF generation |
| `lib/abhyasa-engine/use-demo-state.ts` | LocalStorage-based state hook |
| `app/engine/demo/page.tsx` | Seed/clear mock data |
| `app/engine/teacher/page.tsx` | Teacher dashboard |
| `app/engine/operator/page.tsx` | Operator PDF generation desk |
| `app/engine/principal/page.tsx` | Principal overview |
| `components/engine/demo-shell.tsx` | Shared navigation shell |
| `components/engine/student-gap-card.tsx` | Student gap visualization |
| `components/engine/question-vault-picker.tsx` | Question vault UI |

## How to run

This code was extracted from a Next.js project. To run it, drop the files into a Next.js app with the standard OpenMAIC UI components (`@/components/ui/*`) and call the existing `/api/generate-worksheet-pdf` route.

A fully wired demo exists in the `feat/personalized-worksheets` branch of `shivaram19/OpenMAIC`.
