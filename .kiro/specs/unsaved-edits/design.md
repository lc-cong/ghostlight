# Unsaved Edit Protection - Design

## Technical Approach

### Overview
Implement a lightweight unsaved edit protection system using vanilla JavaScript. Since this is a single HTML file with no dependencies, we'll keep it simple and maintainable.

### Key Design Decisions

1. **Dirty State Tracking**
   - Add `dirty` variable to track unsaved edits
   - Compare current input values with saved cue data on change events
   - Reset dirty state on save and on cue navigation

2. **Confirmation Dialog**
   - Use custom inline modal for better UX and accessibility (not native `confirm()` which blocks all interaction)
   - Modal will be hidden by default and shown when needed
   - Modal will have three buttons with clear labels

3. **Navigation Flow**
   - Intercept navigation actions (GO, Back, Reset, keyboard shortcuts)
   - Check dirty state before proceeding
   - Show modal if dirty, proceed immediately if not

4. **Modal Implementation**
   - Simple overlay with backdrop
   - Three buttons with keyboard navigation support
   - Esc key to cancel
   - Focus trap within modal

### Data Flow

```
User edits cue -> dirty = true
User navigates -> check dirty
  if dirty: show modal
    Save: saveEdits() -> navigate()
    Discard: resetInputs() -> navigate()
    Cancel: close modal, do nothing
  if not dirty: navigate()
```

### Implementation Plan

1. **Add CSS for modal**
   - Overlay styling
   - Modal container styling
   - Button styling

2. **Add HTML for modal**
   - Modal structure with semantic elements
   - Three action buttons
   - ARIA attributes for accessibility

3. **JavaScript Changes**
   - Add dirty tracking logic
   - Modify navigation functions to check dirty state
   - Implement modal show/hide functions
   - Add modal event handlers
   - Update keyboard shortcuts to use new navigation flow

### Files to Modify
- `index.html` (add modal HTML and CSS)
- Inline JavaScript (add dirty tracking and modal logic)

### Accessibility Considerations
- Modal will use `role="dialog"` and `aria-modal="true"`
- Focus will be trapped in modal when open
- Esc key will close modal
- Buttons will have clear, descriptive text
- Screen reader announcements for state changes
