# Workflow Audit: Vague vs. Precise Prompting

## Overview
I built a user profile settings form twice to compare the impact of vague versus precise AI prompting within a Next.js environment.

## Round 1: Vague Prompt Analysis
In the `feature/settings-vague` branch, I asked Claude Sonnet 4.6 (Thinking) to simply "make a settings page with a form."
* **Review Effort:** The result required significant manual intervention and debugging.
* **Correctness & Edge Cases:** The AI defaulted to native HTML5 validation attributes (`required`, `type="email"`). Crucially, it did not handle the `onSubmit` event properly with `e.preventDefault()`, which would cause a full page reload in a Next.js Single Page Application (SPA).
* **Accessibility:** It omitted explicitly linked `<label>` tags and `aria-invalid` attributes, relying solely on placeholder text which fails standard screen reader accessibility checks.
* **AI Mistake Caught:** The AI assumed a generic HTML approach rather than a React/Next.js specific approach, demonstrating that without constraints, it chooses the path of least resistance (and lowest quality).

## Round 2: Precise Prompt Analysis
In the `feature/settings-precise` branch, I provided strict constraints requiring `react-hook-form`, `zod`, Tailwind CSS, and explicit accessibility guidelines, alongside a self-verification step.
* **Review Effort:** While writing the prompt took a few extra minutes, the end-to-end development time was significantly faster because the code worked perfectly on the first execution. 
* **Correctness & Edge Cases:** The form correctly trapped invalid email formats and short names using the Zod schema, preventing submission without reloading the page. The verification step successfully forced the AI to ensure the schema was properly bound to the form resolver.
* **Accessibility:** Full `aria-invalid` attributes and explicitly linked `<label>` elements via `htmlFor` were included perfectly.

## Conclusion
The core lesson is that "vague prompts yield technical debt." Round 2 proved that defining the exact stack, enforcing accessibility requirements, and mandating a self-review step transforms the AI from a chaotic code generator into a reliable coding partner.
