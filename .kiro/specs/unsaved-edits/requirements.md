# Unsaved Edit Protection - Requirements

## Overview
Implement unsaved-edit protection for cue navigation to prevent accidental loss of unsaved cue edits when navigating between cues.

## Acceptance Criteria

### Core Functionality
1. **Dirty State Tracking**
   - A `dirty` boolean must track when the current cue's label or note has been edited but not saved
   - `dirty` becomes `true` when label or note input changes from the saved value
   - `dirty` becomes `false` after clicking "Save cue" button or after loading a new cue

2. **Navigation Protection**
   - When `dirty` is true and user clicks:
     - **GO** button - shows confirmation prompt
     - **Back** button - shows confirmation prompt  
     - **Reset** button - shows confirmation prompt
     - **G** keyboard shortcut - shows confirmation prompt
     - **B** keyboard shortcut - shows confirmation prompt
   - When `dirty` is false, navigation actions proceed immediately without prompting

3. **Confirmation Dialog**
   - Prompt must offer three choices:
     1. **Save & continue** - save edits, then perform navigation action
     2. **Discard & continue** - discard edits, then perform navigation action
     3. **Cancel** - do nothing, stay on current cue with edits intact
   - Dialog must be keyboard accessible (native confirm or custom modal)

4. **Keyboard Shortcuts**
   - G key must trigger GO with protection
   - B key must trigger Back with protection
   - Shortcut toggle must continue working

### Non-Functional Requirements
1. **Backward Compatibility**
   - Sound toggle must continue working
   - Shortcut toggle must continue working
   - Export/Import must continue working
   - localStorage persistence must continue working

2. **Accessibility**
   - Confirmation dialog must be keyboard accessible
   - Focus management must be considered for custom modal option

3. **User Experience**
   - No unnecessary prompts when no edits exist
   - Clear feedback about unsaved changes
   - Consistent behavior across all navigation methods

### Edge Cases
1. **Multiple unsaved edits** - protection should work for both label and note changes
2. **Empty label** - saving should still validate label is not empty
3. **Cancel action** - user returns to same cue with unsaved edits intact
4. **Discard action** - original saved values restored, edits lost
5. **Save action** - edits persist, navigation proceeds
