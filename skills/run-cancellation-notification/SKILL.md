---
name: run-cancellation-notification
description: Create, revise, or remove an SFFR weekly run/walk cancellation notice on a ClubExpress page. Use for weather cancellations, holidays, and other one-time cancellations on Monday, Tuesday, Thursday, or Saturday.
---

# SFFR run cancellation notification

## Confirm the event

Open `modules/weekly-runs/DAY.html` on the current branch. Replace DAY throughout with the lowercase weekday. Use the page’s scheduled time and the requested cancellation date in America/Los_Angeles. Resolve “tonight” or “tomorrow” to a calendar date and check the weekday. Clarify conflicting details before editing.

## Add or update the notice

Place the card inside the hero container immediately after the photo or the **entire** slideshow, including its controls. Keep it outside the slides. Leave the recurring schedule, route and photos intact. Update an existing notice for the same event in place, including legacy weather or holiday cards. Preserve unrelated announcements.

Use the following markup. Replace all uppercase placeholders and HTML-escape the text. Keep the heading ID unique and match it to `aria-labelledby`.

```html
<aside class="DAY-cancellation-notice" aria-labelledby="DAY-cancellation-heading">
    <span class="DAY-cancellation-label">LABEL</span>
    <h2 id="DAY-cancellation-heading">No WEEKDAY PERIOD run/walk on MONTH DATE</h2>
    <p>MESSAGE</p>
</aside>
```

- Use “Weather update” for weather, “Holiday schedule update” for holidays, or “Schedule update” otherwise.
- Spell out the weekday and month. Use morning or evening as shown on the page. Include the year when needed for clarity.
- State the canceled start time and any supplied reason in one short sentence. Include an alternate meetup only if confirmed. For weather, a brief “Stay safe, FrontRunners!” is appropriate.

The approved Tuesday example reads “No Tuesday evening run/walk on December 29” followed by “We’ve canceled the 6:30 PM run/walk due to rain and high winds in San Francisco. Stay safe, FrontRunners!” Use the actual event details for each new notice.

## Match the approved design

Reuse equivalent scoped styles if present. Otherwise add these rules once at the end of the module’s existing style block, outside media queries. Use the same DAY prefix in CSS and HTML.

```css
.DAY-cancellation-notice {
    max-width: 920px;
    margin: 30px auto 0;
    padding: 25px;
    border: 2px solid #d94f91;
    border-radius: 20px;
    background: #fff7fb;
    box-shadow: 0 10px 28px rgba(87, 38, 75, .1);
    text-align: left;
}
.DAY-cancellation-label {
    display: inline-block;
    margin-bottom: 9px;
    padding: 5px 11px;
    border-radius: 999px;
    background: #d94f91;
    color: #fff;
    font-size: 12px;
    font-weight: 800;
    letter-spacing: .08em;
    text-transform: uppercase;
}
.DAY-cancellation-notice h2 {
    margin: 0 0 9px;
    color: var(--purple);
    font-size: clamp(24px, 4vw, 31px);
    line-height: 1.2;
}
.DAY-cancellation-notice p {
    max-width: none;
    margin: 0;
    color: var(--muted);
    font-size: 16px;
    line-height: 1.65;
}
```

## Verify and remove

Check that the date, time and reason match the request. Confirm one notice per affected event, no unresolved placeholders, and a readable layout at phone and desktop widths. Check that the carousel controls remain usable. Review the diff for unrelated changes.

When asked to clear the notice, remove only the matching card and any styles used exclusively by it. The HTML is static and remains visible until removed. Distinguish GitHub updates from live ClubExpress publication when reporting completion.
