# Bonus Prize: Best AI-Powered Workflow Story

How AI accelerated building **Skyline Rush** for the Cloud9 x JetBrains: Sky's The Limit Hackathon 2026.

## The workflow

1. **Research before code.** An AI assistant read the official hackathon page, verified the categories, prizes, deadline, and submission requirements, and compared the three categories by effort vs. demo-ability for a solo builder. That analysis pointed to Category 3 (Event Mini Game) and a design brief: one click to start, one minute per round, one score to beat.
2. **Prototype in one pass.** From that brief, the assistant generated a complete playable prototype — a single dependency-free HTML file with the game loop, combo multiplier, golden targets, difficulty ramp, rank screen, and local best score — and syntax-checked the JavaScript before handing it over.
3. **Human tuning in WebStorm.** I opened the project in JetBrains WebStorm, used live preview and the JS debugger to playtest and tune the difficulty curve (target size, lifetime, spawn interval as functions of elapsed time), and made the final gameplay decisions myself.
4. **Submission assets.** The assistant drafted the README, Devpost project description, methodology write-up, and demo video script from the same brief; I reviewed and edited everything before it went into the submission form. It also created the public GitHub repository, enabled GitHub Pages for the live demo, and pre-filled the Devpost draft for my final review.

## What AI changed

The blank-page phase disappeared: instead of spending the first weekend on scaffolding and boilerplate, I started from a working game and spent my time on the part that actually differentiates a booth game — feel, pacing, and the final-ten-seconds tension. AI handled research, first-draft code, and paperwork; WebStorm was where the game got good.

## Tools

JetBrains WebStorm (development, debugging, tuning), an AI coding assistant (research, prototype, documentation drafts), GitHub Pages (live demo hosting).
