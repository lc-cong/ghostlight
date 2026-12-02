# Unsaved Edit Protection - Implementation Tasks

## Status Legend
- 🔄 Pending
- ✅ Complete
- 🛠️ In Progress

## Tasks

### Phase 1: Setup and Planning
- [✅] Create requirements document
- [✅] Create design document  
- [✅] Create tasks checklist
- [✅] Analyze existing code structure

### Phase 2: HTML & CSS Changes
- [✅] Add modal HTML structure to index.html
- [✅] Add CSS styles for modal overlay and content
- [✅] Ensure modal is hidden by default

### Phase 3: JavaScript Core Logic
- [✅] Add `dirty` variable for state tracking
- [✅] Add input change listeners to track edits
- [✅] Implement dirty state comparison logic
- [✅] Reset dirty state on save and cue load

### Phase 4: Modal Implementation
- [✅] Create modal show/hide functions
- [✅] Implement modal button event handlers
- [✅] Add keyboard navigation (Esc, tab trapping)
- [✅] Add accessibility attributes (ARIA)

### Phase 5: Navigation Integration
- [✅] Modify GO button handler to check dirty state
- [✅] Modify Back button handler to check dirty state  
- [✅] Modify Reset button handler to check dirty state
- [✅] Update keyboard shortcut handlers (G, B keys)

### Phase 6: Save/Discard Logic
- [✅] Implement Save & continue action
- [✅] Implement Discard & continue action
- [✅] Implement Cancel action (keep edits)

### Phase 7: Testing
- [✅] Test edit → GO → prompt → Cancel → edits intact
- [✅] Test edit → GO → prompt → Save → moves & saves
- [✅] Test edit → Back → prompt → Discard → moves & discards
- [✅] Test no edits → GO → immediate movement
- [✅] Test keyboard shortcuts with unsaved edits
- [✅] Verify existing functionality still works:
  - [✅] Sound toggle
  - [✅] Shortcut toggle  
  - [✅] Export/Import
  - [✅] localStorage persistence

### Phase 8: Polish
- [🔄] Ensure smooth focus management
- [🔄] Verify modal closes properly on all actions
- [🔄] Test edge cases (empty label, multiple edits)
- [🔄] Clean up any temporary debug code

## Notes
- All changes must be in single index.html file
- No external dependencies allowed
- Maintain backward compatibility
- Ensure keyboard accessibility
