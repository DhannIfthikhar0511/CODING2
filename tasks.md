# Implementation Plan: Interactive Login Page

## Overview

Build a self-contained `login.html` file with embedded CSS and vanilla JavaScript. The implementation proceeds in layers: HTML structure first, then CSS styling, then the JavaScript Validator module, then the password toggle and submission handler, and finally integration and accessibility wiring. Property-based tests use [fast-check](https://github.com/dubzzz/fast-check) and cover the ten correctness properties defined in the design.

## Tasks

- [x] 1. Create the HTML structure
  - Create `login.html` with a semantic `<form id="login-form">` containing:
    - A visible `<h1>` heading identifying the form
    - Email `<input type="email" id="email" autocomplete="email">` wrapped in `<div class="field-group">` with a `<label for="email">` and `<span class="error-message" id="email-error" aria-live="polite">`
    - Password `<input type="password" id="password" autocomplete="current-password">` wrapped in `<div class="field-group">` with a `<label for="password">` and `<span class="error-message" id="password-error" aria-live="polite">`
    - Password toggle `<button type="button" aria-label="Show password" id="password-toggle">`
    - Submit `<button type="submit">` with visible text and an accessible name
    - Form-level error `<div role="alert" id="form-error">` (hidden by default)
    - Success state `<div id="success-message">` (hidden by default)
  - Add `aria-describedby` on each `<input>` pointing to its corresponding error `<span>` id
  - _Requirements: 1.1, 1.2, 1.3, 1.4, 5.1, 5.3, 5.4, 5.5, 5.6_

- [x] 2. Implement CSS styling and responsive layout
  - [x] 2.1 Write base styles and CSS custom properties
    - Define CSS custom properties for colors, spacing, border-radius, and transition timing
    - Style the page body with a centered layout using CSS Flexbox
    - Style the card container (centered, max-width ~400 px, box-shadow, padding)
    - _Requirements: 6.1, 6.3_

  - [x] 2.2 Style form fields and state classes
    - Style `<label>`, `<input>`, and `.field-group` elements
    - Add distinct visual styles for default, `:focus` (with visible Focus_Indicator outline), and `.field--error` states
    - Style `.error-message` spans (red text, hidden by default, visible when `.field--error` is active)
    - _Requirements: 5.2, 6.3_

  - [x] 2.3 Style the submit button and password toggle
    - Style the Submit_Button with a primary color, hover state, and disabled state
    - Style the Password_Toggle as an icon/text button visually associated with the password field
    - Add `.btn--loading` class styles (spinner or "Loading…" text, cursor not-allowed)
    - _Requirements: 3.1, 4.3, 6.5_

  - [x] 2.4 Add responsive media query
    - Add `@media (max-width: 767px)` block: form occupies full available width with appropriate padding, no horizontal scroll
    - Verify layout at 320 px minimum width
    - _Requirements: 6.2_

  - [x] 2.5 Style success state and form-level error banner
    - Style `#success-message` (hidden by default, shown on success)
    - Style `#form-error` banner (hidden by default, shown on submission error)
    - _Requirements: 4.1, 4.2, 4.4_

- [ ] 3. Implement the Validator module
  - [-] 3.1 Implement `validateEmail(value)` and `validatePassword(value)`
    - Write `validateEmail`: returns `{ valid: false, message: "Email address is required." }` for empty/whitespace; returns `{ valid: false, message: "Please enter a valid email address." }` for strings not matching `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`; returns `{ valid: true, message: "" }` otherwise
    - Write `validatePassword`: returns `{ valid: false, message: "Password is required." }` for empty/whitespace; returns `{ valid: false, message: "Password must be at least 8 characters." }` for length < 8; returns `{ valid: true, message: "" }` otherwise
    - Export or expose both functions (IIFE or ES module)
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ]* 3.2 Write property tests for `validateEmail` (Properties 1–3)
    - **Property 1: Empty email is always invalid** — `fc.string()` filtered to whitespace-only → `valid === false` and `message` non-empty
    - **Property 2: Malformed email is always invalid** — arbitrary strings not matching `local@domain.tld` pattern → `valid === false`
    - **Property 3: Valid email is always accepted** — generated `local@domain.tld` strings (no whitespace, no `@` in parts) → `valid === true`
    - **Validates: Requirements 2.1, 2.2**
    - Tag: `// Feature: interactive-login-page, Property {1|2|3}: ...`

  - [ ]* 3.3 Write property tests for `validatePassword` (Properties 4–6)
    - **Property 4: Empty password is always invalid** — whitespace-only strings → `valid === false` and `message` non-empty
    - **Property 5: Short password is always invalid** — `fc.string({ maxLength: 7 })` → `valid === false`
    - **Property 6: Password of length ≥ 8 is always valid** — `fc.string({ minLength: 8 })` → `valid === true`
    - **Validates: Requirements 2.3, 2.4**
    - Tag: `// Feature: interactive-login-page, Property {4|5|6}: ...`

  - [ ] 3.4 Implement `validateForm(formData)` and inline error display
    - Write `validateForm({ email, password })`: calls both validators, returns `true` only if both pass
    - Implement `showFieldError(fieldId, message)` and `clearFieldError(fieldId)` helpers that add/remove `.field--error` class and set/clear the error `<span>` text
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.6_

  - [ ] 3.5 Attach real-time `input` event listeners for error clearing
    - On each field's `input` event, if the field currently has `.field--error`, re-validate and clear the error when the value becomes valid
    - _Requirements: 2.5_

  - [ ]* 3.6 Write property test for error-cleared-on-correction (Property 7)
    - **Property 7: Error cleared on correction** — simulate setting a field to an invalid value (error shown), then provide a valid value and fire `input` → error message is empty string
    - **Validates: Requirements 2.5**
    - Tag: `// Feature: interactive-login-page, Property 7: ...`

- [ ] 4. Checkpoint — Ensure all Validator tests pass
  - Run the test suite; confirm Properties 1–7 and all unit tests pass. Ask the user if any questions arise before continuing.

- [ ] 5. Implement the PasswordToggle controller
  - [ ] 5.1 Implement `initPasswordToggle(inputEl, toggleEl)`
    - Toggle `inputEl.type` between `"password"` and `"text"` on each click
    - Update `toggleEl.setAttribute("aria-label", ...)` to `"Hide password"` when type is `"text"` and `"Show password"` when type is `"password"`
    - Update any visible icon or label text to reflect the current state
    - _Requirements: 3.2, 3.3, 3.4, 5.5_

  - [ ]* 5.2 Write property tests for PasswordToggle (Properties 8–9)
    - **Property 8: Toggle is an involution** — starting from either initial state, toggling twice returns `inputEl.type` to its original value
    - **Property 9: aria-label reflects state** — after any number of toggles, `aria-label` is `"Hide password"` iff `type === "text"`, and `"Show password"` iff `type === "password"`
    - **Validates: Requirements 3.2, 3.3, 3.4, 5.5**
    - Tag: `// Feature: interactive-login-page, Property {8|9}: ...`

- [ ] 6. Implement the SubmissionHandler
  - [ ] 6.1 Implement submission lifecycle state management
    - On `submit` event: call `validateForm`; if invalid, show field errors and return (prevent default)
    - If valid: transition to `loading` state — disable Submit_Button, add `.btn--loading` class, clear any previous form-level error
    - After simulated async delay (1–2 s via `setTimeout`): randomly or deterministically resolve to `success` or `error` state
    - On `success`: hide `#login-form`, show `#success-message`
    - On `error`: re-enable Submit_Button, remove `.btn--loading`, show `#form-error` banner with error text
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 2.6_

  - [ ]* 6.2 Write unit tests for SubmissionHandler states
    - Test: submit with invalid fields → errors shown, form not hidden
    - Test: submit with valid fields → button disabled and `.btn--loading` added during loading
    - Test: success resolution → form hidden, success message visible
    - Test: error resolution → form-level error banner visible, button re-enabled
    - _Requirements: 4.1, 4.2, 4.3, 4.4_

- [ ] 7. Wire all components together in `login.html`
  - [ ] 7.1 Integrate Validator, PasswordToggle, and SubmissionHandler into the page
    - In the `<script>` block (or linked JS file), call `initPasswordToggle(...)` on DOMContentLoaded
    - Attach the `submit` event listener that invokes `validateForm` and the SubmissionHandler
    - Attach `input` listeners for real-time error clearing (Requirement 2.5)
    - Ensure `aria-describedby` on each `<input>` correctly references its error `<span>` id
    - _Requirements: 1.1, 1.4, 2.5, 2.6, 5.1, 5.3_

  - [ ]* 7.2 Write property test for aria-describedby association (Property 10)
    - **Property 10: Error message is associated with its field via aria-describedby** — for any field displaying an error, `input.getAttribute("aria-describedby")` matches the `id` of the visible error `<span>`
    - **Validates: Requirements 5.3**
    - Tag: `// Feature: interactive-login-page, Property 10: ...`

  - [ ]* 7.3 Write integration tests for end-to-end flows
    - Submit with all fields empty → both error messages appear
    - Submit with valid values → success state shown, form hidden
    - Submit with valid values → loading state disables button
    - Toggle password visibility → field type changes, aria-label updates
    - Correct an invalid field → error message disappears on input
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 3.2, 3.3, 4.1, 4.2, 4.3_

- [ ] 8. Final checkpoint — Ensure all tests pass
  - Run the full test suite (unit, property, integration). Confirm all tests pass and the page renders correctly at 375 px and 1280 px viewports. Ask the user if any questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Property tests use [fast-check](https://github.com/dubzzz/fast-check) with a minimum of 100 runs each
- Unit tests and property tests are complementary — both should be present for the Validator module
- Full WCAG 2.1 AA compliance (Requirement 6.4) requires manual testing with assistive technologies; automated axe-core checks catch a significant subset but cannot guarantee complete compliance
