# CLAUDE.md — Osmotic (OSMO Clone)

This file is the project context for Claude Code. Read it in full before writing any code.

## Project identity

**Project name:** Osmotic
**Category:** Ed-Tech, Computer Vision (iPad/web-based)
**Problem statement:** Replicate OSMO's core functionality — a computer-vision math game that recognizes physical number tiles (0–9) and creates an interactive math learning experience.
**Target platform:** iPad Safari (primary), any WebRTC-capable browser (fallback).
**Stack:** Next.js 14 (App Router) + TypeScript + TensorFlow.js + Tailwind.
**Author:** Alan Garber, for Superbuilders hiring project (technical contact: Patrick Skinner).

## Why this matters (learning-science rationale)

OSMO's core insight is the **reduction of extraneous cognitive load via physical manipulatives**. Per Sweller's Cognitive Load Theory (1988), working memory is finite, and abstract symbolic notation (digits on a screen, without embodiment) imposes extraneous load that crowds out schema formation. Physical manipulatives offload working memory into the environment, freeing cognitive resources for the germane load of actually building mathematical schemas.

Montessori's century-old work on number rods and Pouw, van Gog & Paas (2014) on embodied cognition in mathematics education both argue the same point empirically: children learn arithmetic faster when they can touch and arrange the numbers. OSMO's specific contribution is preserving that tactile advantage while adding feedback timing and problem variety that unaided manipulatives can't deliver.

**Design consequence for this clone:** Every design decision should be justifiable against "does this reduce extraneous load, or increase it?" Avoid:
- Unnecessary UI chrome competing with the math
- Text-heavy explanations of how to play
- Long animations between problems
- Negative/punishing feedback (undermines SDT competence need)

Do:
- Immediate visual feedback on tile recognition
- Positive reinforcement for correct answers
- Gentle, non-punishing correction for incorrect answers
- Problem difficulty that matches Vygotsky's Zone of Proximal Development (70–95% success rate)

## Functional requirements (from the assignment)

1. Real-time camera feed processing
2. Digit recognition (0–9) from physical tiles
3. Math problem generation
4. Answer validation
5. Interactive feedback system
6. Positive reinforcement for correct answers
7. Encouraging feedback for incorrect answers
8. Clear user interface for math problems

All required. None optional.

## Architecture

### Pages (App Router)

| Route | Purpose |
|---|---|
| `/` | Landing / start screen. Brief explanation, "Start" button. |
| `/play` | The game. Camera feed, problem display, answer zone, feedback. |
| `/about` | Learning-science explanation. One paragraph, for Patrick or curious parents. |

### Components

| Component | Responsibility |
|---|---|
| `<CameraFeed />` | Requests camera access via `getUserMedia`, renders the live video stream, exposes a canvas snapshot function. Handles permissions errors with user-friendly messages. |
| `<DigitRecognizer />` | Loads the TensorFlow.js MNIST model on mount, accepts image tensors, returns recognized digit + confidence. Must cache the model. |
| `<ProblemDisplay />` | Renders the current math problem prominently. Large font, high contrast. |
| `<AnswerZone />` | Visible overlay on the camera feed showing where to place tiles. Draws a bounding box. |
| `<FeedbackPanel />` | Shows correct/incorrect feedback with encouraging copy. Animates in/out. |
| `<GameShell />` | Orchestrates all of the above. State machine: idle → problem → detecting → evaluating → feedback → next. |

### Core logic files

| File | Responsibility |
|---|---|
| `lib/problem-generator.ts` | Generates math problems by difficulty level. Returns `{ question: string, answer: number, operands: number[] }`. |
| `lib/evaluator.ts` | Takes a recognized digit (or digit sequence) and the expected answer, returns `{ isCorrect: boolean, feedback: string }`. |
| `lib/vision-pipeline.ts` | Orchestrates snapshot → preprocess → recognize. Handles the image preprocessing that MNIST models expect (grayscale, 28×28, centered, inverted). |
| `lib/feedback-copy.ts` | Pool of encouraging feedback strings. Randomized so it doesn't feel robotic. |

## Technical approach — the computer vision pipeline

This is the part most likely to eat time. Read this section twice.

### Approach

Do NOT train a model from scratch. Use a pre-trained MNIST digit recognizer. Two solid options:

1. **TensorFlow.js MNIST tutorial model** — published by Google, runs in-browser, ~2MB. [https://www.tensorflow.org/js/tutorials/training/handwritten_digit_cnn](https://www.tensorflow.org/js/tutorials/training/handwritten_digit_cnn) — you can load the converted pretrained model directly.
2. **`@tensorflow-models/mnist`** — if it exists as an npm package, use it; otherwise fall back to option 1.

MNIST is trained on handwritten digits. Physical plastic/paper number tiles will look different (printed fonts, bold shapes). This is OK — MNIST generalizes reasonably well, and a 70–80% recognition rate is acceptable for v1.

### Preprocessing pipeline

MNIST expects:
- 28×28 pixel input
- Grayscale
- Black background, white digit (MNIST is inverted from typical printed digits)
- Centered within the frame

So the pipeline is:

1. Capture frame from `<video>` element to a `<canvas>`
2. Crop to the answer zone (the bounding box overlaid on the feed)
3. Convert to grayscale
4. Binarize with threshold (make it pure black/white to handle lighting variance)
5. Invert colors (MNIST convention)
6. Resize to 28×28
7. Convert to tensor, normalize to [0, 1]
8. Run `model.predict(tensor)`
9. Return argmax of output + confidence score

The cropping step is the one most likely to need tuning. Start with a centered 200×200 pixel region, adjust based on how it performs.

### Digit sequences (2-digit answers)

For answers > 9, the player places multiple tiles side by side. v1 approach: split the answer zone into 2 or 3 horizontal sub-regions, recognize each independently, concatenate digits.

v1 scope: single-digit answers only. Problems are generated to have answers in 0–9. Stretch: 2-digit answers and 2-digit operands.

## Game flow

1. **Landing page:** Title "Osmotic", one-line description, "Start" button.
2. **Camera permission:** Browser prompts for camera access. On denial, show fallback UI.
3. **Start of game:** Welcome screen explains placement. "Place your number tiles in the green box to answer!"
4. **Problem presented:** e.g., "3 + 4 = ?" in large type above the camera feed.
5. **Player places tile(s):** Camera sees the tile in the answer zone.
6. **Recognition:** System runs the CV pipeline 2× per second (500ms intervals). When a stable digit is detected for 1 second (2 consecutive identical reads), evaluate.
7. **Feedback:** "Yes! 3 + 4 = 7" (correct) or "Good try! 3 + 4 is 7, not 6" (incorrect). Neutral on incorrect — never "wrong" or "no."
8. **Next problem:** Auto-advance after 2 seconds.
9. **Session end (stretch):** After N problems, show "Great job! You solved X of Y problems."

## Difficulty levels

v1: one difficulty. Single-digit addition, operands 0–5, answers 0–9. Stretch: add subtraction, then addition up to 18 (2-digit answers).

## UI/UX principles

- **Minimal chrome.** The camera feed and problem should dominate the screen.
- **Large fonts.** Readable from across the room (the tablet will be on a table, not in a child's hand).
- **High contrast.** Green for correct, a warm yellow (never red) for "try again."
- **No timers, no scoreboards.** v1 is exploratory play, not testing.
- **iPad-first layout.** Design for a 9.7"–12.9" screen held in landscape. But the layout should degrade reasonably on laptop browsers for development.

## Footguns

1. **Safari camera permissions are strict.** HTTPS is required for `getUserMedia` in Safari — localhost is fine, but if you deploy to a custom domain you need TLS. For development, `localhost:3000` is fine in Safari.
2. **TensorFlow.js model loading is slow on first load.** Show a loading spinner during model initialization (~3–5 seconds). Cache aggressively.
3. **Camera access from iPad Safari requires user gesture.** The `getUserMedia` call must be triggered by a user click, not on page load. That's why `/play` has a "Start Camera" button.
4. **MNIST expects specific formatting.** If recognition accuracy is terrible, the problem is almost always preprocessing (wrong polarity, wrong threshold, bad crop). Debug by drawing the 28×28 input tensor to a visible canvas during development.
5. **Mobile Safari is RAM-constrained.** Do not load additional TF.js models unless necessary. Release tensors (`tensor.dispose()`) after each inference to avoid memory bloat.

## Deployment

- **Dev:** `npm run dev`, visit `localhost:3000` on laptop to iterate. Point iPad Safari at `http://<your-laptop-ip>:3000` on the same LAN to test on actual iPad.
- **Demo:** Run on laptop with camera pointed at tiles. Or deploy to Vercel and open URL on iPad. Vercel has free tier; setup is 2 minutes.

## Out of scope for v1

- User accounts / persistence
- Multiple difficulty levels
- Multi-digit answers
- Subtraction, multiplication
- Parent reports / analytics
- Accessibility audit (worth doing v2)
- Actual physical tile set (use any printed digits 0–9 — even handwritten on paper works for MNIST)