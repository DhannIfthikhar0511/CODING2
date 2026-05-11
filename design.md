# Design Document: Interactive Login Page

## Overview

The interactive login page is a self-contained, front-end-only component built with HTML5, CSS, and vanilla JavaScript. It provides a polished credential-entry interface with real-time client-side validation, accessible form controls, and clear visual feedback for success and error states. No frameworks, build tools, or backend services are required — the entire feature ships as a single HTML file (with embedded or linked CSS/JS).

The primary goals are:

- **Correctness**: Validation logic reliably enforces email format and password length rules.
- **Accessibility**: All interactive elements are keyboard-navigable, screen-reader-friendly, and WCAG 2.1 AA compliant.
- **Responsiveness**: The layout adapts cleanly from mobile (< 768 px) to desktop (≥ 768 px).
- **User experience**: Inline error messages, a password-visibility toggle, and submission feedback give users immediate, clear guidance.

---

## Architecture

The feature is a single HTML file with three logical layers:

```
┌─────────────────────────────────────────────┐
│                  login.html                 │
│                                             │
│  ┌─────────────┐  ┌──────────┐  ┌────────┐ │
│  │  Structure  │  │  Style   │  │ Logic  │ │
│  │  (HTML5)    │  │  (CSS)   │  │  (JS)  │ │
│  └─────────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────────┘
```

**Structure (HTML5)** — Semantic markup: `<form>`, `<label>`, `<input>`, `<button>`, ARIA attributes.

**Style (CSS)** — Custom properties for theming, responsive layout via CSS Grid/Flexbox, state-based classes (`field--error`, `field--focused`, `btn--loading`, `btn--disabled`), and media queries.

**Logic (JavaScript)** — A `Validator` module that handles:
- Real-time inline validation on `input` events
- Full validation on `submit` events
- Password-visibility toggle
- Simulated async submission with loading/success/error states

No module bundler is needed. The JS is written as a plain IIFE (Immediately Invoked Function Expression) or a small ES module loaded with `type="module"`.

---

## Components and Interfaces

### 1. LoginForm Component (HTML)

The root `<form>` element with `id="login-form"`. Contains:

| Element | Role |
|---|---|
| `<h1>` / `<h2>` | Visible heading identifying the form |
| `EmailField` | `<input type="email" id="email" autocomplete="email">` |
| `PasswordField` | `<input type="password" id="password" autocomplete="current-password">` |
| `PasswordToggle` | `<button type="button" aria-label="Show password">` |
| `SubmitButton` | `<button type="submit">` with accessible name |
| `FormErrorBanner` | `<div role="alert">` for form-level errors |

Each field is wrapped in a `<div class="field-group">` that also contains its `<label>` and an `<span class="error-message" id="{field}-error" aria-live="polite">` for inline errors.

### 2. Validator Module (JavaScript)

Public interface:

```js
const Validator = {
  // Validate a single field value; returns { valid: boolean, message: string }
  validateEmail(value: string): ValidationResult,
  validatePassword(value: string): ValidationResult,

  // Run full form validation; returns true if all fields pass
  validateForm(formData: { email: string, password: string }): boolean,

  // Attach event listeners to the form
  init(formElement: HTMLFormElement): void,
};
```

### 3. PasswordToggle Controller (JavaScript)

Handles toggling `input.type` between `"password"` and `"text"` and updating the toggle button's `aria-label` and icon/text.

```js
function initPasswordToggle(inputEl: HTMLInputElement, toggleEl: HTMLButtonElement): void
```

### 4. SubmissionHandler (JavaScript)

Simulates an async login request (e.g., `setTimeout` of 1–2 s). Manages three states:

| State | Submit Button | Form Visibility | Feedback |
|---|---|---|---|
| `idle` | Enabled | Visible | — |
| `loading` | Disabled + spinner | Visible | — |
| `success` | — | Hidden | Success message shown |
| `error` | Re-enabled | Visible | Form-level error banner |

---

## Data Models

### ValidationResult

```js
/**
 * @typedef {Object} ValidationResult
 * @property {boolean} valid   - Whether the field value passes validation
 * @property {string}  message - Human-readable error message (empty string when valid)
 */
```

### FormState

```js
/**
 * @typedef {'idle' | 'loading' | 'success' | 'error'} SubmissionStatus
 *
 * @typedef {Object} FormState
 * @property {SubmissionStatus} status       - Current submission lifecycle state
 * @property {string}           emailError   - Current error message for email field ('' = none)
 * @property {string}           passwordError - Current error message for password field ('' = none)
 * @property {string}           formError    - Current form-level error message ('' = none)
 * @property {boolean}          passwordVisible - Whether password characters are shown
 */
```

### Validation Rules

| Field | Rule | Error Message |
|---|---|---|
| Email | Non-empty | "Email address is required." |
| Email | Matches RFC 5322 pattern | "Please enter a valid email address." |
| Password | Non-empty | "Password is required." |
| Password | Length ≥ 8 characters | "Password must be at least 8 characters." |

The email regex used is a practical RFC 5322 subset:

```
/^[^\s@]+@[^\s@]+\.[^\s@]+$/
```

(A stricter full RFC 5322 regex is impractical for client-side use; this pattern covers the vast majority of real addresses.)

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Empty email is always invalid

*For any* call to `validateEmail` with an empty string or a string composed entirely of whitespace, the result SHALL have `valid === false` and a non-empty `message`.

**Validates: Requirements 2.1**

### Property 2: Malformed email is always invalid

*For any* string that does not contain exactly one `@` character with non-empty local and domain parts (i.e., does not match the accepted email pattern), `validateEmail` SHALL return `valid === false`.

**Validates: Requirements 2.2**

### Property 3: Valid email is always accepted

*For any* string of the form `local@domain.tld` where `local`, `domain`, and `tld` are non-empty and contain no whitespace or `@`, `validateEmail` SHALL return `valid === true`.

**Validates: Requirements 2.2**

### Property 4: Empty password is always invalid

*For any* call to `validatePassword` with an empty string or a string composed entirely of whitespace, the result SHALL have `valid === false` and a non-empty `message`.

**Validates: Requirements 2.3**

### Property 5: Short password is always invalid

*For any* string with length strictly less than 8 characters, `validatePassword` SHALL return `valid === false`.

**Validates: Requirements 2.4**

### Property 6: Password of length ≥ 8 is always valid

*For any* non-empty string with length ≥ 8, `validatePassword` SHALL return `valid === true`.

**Validates: Requirements 2.4**

### Property 7: Error cleared on correction

*For any* field that currently has an error message displayed, providing a valid value and triggering an `input` event SHALL result in the error message being removed (empty string).

**Validates: Requirements 2.5**

### Property 8: Password toggle is an involution

*For any* initial visibility state of the password field, toggling the Password_Toggle twice SHALL return the field's `type` attribute to its original value.

**Validates: Requirements 3.2, 3.3**

### Property 9: Toggle aria-label reflects state

*For any* visibility state of the password field, the `aria-label` of the Password_Toggle SHALL be `"Hide password"` when the field type is `"text"` and `"Show password"` when the field type is `"password"`.

**Validates: Requirements 3.4, 5.5**

### Property 10: Error message is associated with its field via aria-describedby

*For any* field that has an error message displayed, the `aria-describedby` attribute on that field's `<input>` element SHALL reference the `id` of the corresponding error message element.

**Validates: Requirements 5.3**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Empty email on submit | Inline error adjacent to email field; submission blocked |
| Invalid email format on submit | Inline error adjacent to email field; submission blocked |
| Empty password on submit | Inline error adjacent to password field; submission blocked |
| Password < 8 chars on submit | Inline error adjacent to password field; submission blocked |
| User corrects a field | Error message cleared on next `input` event |
| Simulated submission failure | Form-level error banner shown; submit button re-enabled; form remains visible |
| Multiple simultaneous submits | Submit button disabled during loading state; duplicate submissions prevented |

All error messages are associated with their fields via `aria-describedby` so screen readers announce them automatically. Form-level errors use `role="alert"` for immediate announcement.

---

## Testing Strategy

### Unit Tests (Validator Module)

The `Validator` module is a set of pure functions with no DOM dependencies, making it ideal for unit and property-based testing.

**Example-based unit tests** cover:
- Specific valid email addresses (e.g., `user@example.com`)
- Specific invalid email addresses (e.g., `notanemail`, `@domain.com`, `user@`)
- Boundary password lengths (7 chars → invalid, 8 chars → valid)
- Empty and whitespace-only inputs for both fields

**Property-based tests** (using [fast-check](https://github.com/dubzzz/fast-check) for JavaScript) cover Properties 1–10 above. Each test runs a minimum of 100 iterations.

Tag format: `// Feature: interactive-login-page, Property {N}: {property_text}`

Example:

```js
// Feature: interactive-login-page, Property 5: Short password is always invalid
fc.assert(
  fc.property(
    fc.string({ maxLength: 7 }),
    (pwd) => {
      const result = Validator.validatePassword(pwd);
      return result.valid === false;
    }
  ),
  { numRuns: 100 }
);
```

### Integration / Interaction Tests

Using a DOM testing library (e.g., [Testing Library](https://testing-library.com/) with jsdom, or Playwright for end-to-end):

- Submit form with all fields empty → both error messages appear
- Submit form with valid values → success state shown, form hidden
- Submit form with valid values → loading state disables button
- Toggle password visibility → field type changes, aria-label updates
- Correct an invalid field → error message disappears on input

### Accessibility Checks

- Run [axe-core](https://github.com/dequelabs/axe-core) against the rendered page to catch ARIA violations, missing labels, and contrast issues
- Manual keyboard navigation test: Tab through all fields and controls in logical order
- Screen reader smoke test with NVDA or VoiceOver

> **Note**: Full WCAG 2.1 AA compliance (Requirement 6.4) requires manual testing with assistive technologies and expert accessibility review. Automated tools like axe-core catch a significant subset of issues but cannot guarantee complete compliance.

### Responsive Layout Tests

- Visual regression snapshots at 375 px (mobile) and 1280 px (desktop) viewports
- Verify no horizontal scroll at 320 px minimum width
