# Stopwatch Web Application Specification

## Project Overview
- **Project Name**: Precision Stopwatch
- **Type**: Interactive Web Application (Single HTML)
- **Core Functionality**: A feature-rich stopwatch with start/pause/reset controls and lap time tracking
- **Target Users**: Anyone needing to measure time intervals accurately

## UI/UX Specification

### Layout Structure
- **Container**: Centered card (max-width: 480px) with generous padding
- **Sections**:
  1. Header with app title
  2. Time display area (main focus)
  3. Control buttons row
  4. Lap times list area (scrollable)

### Visual Design

#### Color Palette
- **Background**: `#0a0a0f` (deep dark)
- **Card Background**: `#12121a` with subtle border `#2a2a3a`
- **Primary Accent**: `#00ff88` (neon green)
- **Secondary Accent**: `#ff6b6b` (coral red for reset/lap)
- **Tertiary**: `#ffd93d` (golden yellow for pause)
- **Text Primary**: `#ffffff`
- **Text Secondary**: `#8888aa`
- **Lap Item Background**: `#1a1a25`

#### Typography
- **Font Family**: 'JetBrains Mono' for time display, 'Outfit' for UI elements
- **Time Display**: 72px, bold, letter-spacing: 4px
- **Milliseconds**: 36px, same family
- **Headings**: 24px, weight 600
- **Body/Buttons**: 14px, weight 500, uppercase

#### Spacing System
- Card padding: 40px
- Section gaps: 32px
- Button gaps: 16px
- Border radius: 16px (card), 12px (buttons), 8px (lap items)

#### Visual Effects
- Card: subtle box-shadow with accent color glow
- Buttons: scale transform on hover (1.05), smooth transitions
- Active button: pulsing glow effect
- Time display: subtle text-shadow for depth
- Lap items: slide-in animation from right
- Glassmorphism effect on card

### Components

#### Time Display
- Format: HH:MM:SS.ms (hours, minutes, seconds, milliseconds)
- Milliseconds shown in smaller font below main time
- Pulsing dot indicator when running

#### Control Buttons
- **Start**: Green accent, shows "START" or "RESUME"
- **Pause**: Yellow accent, shows "PAUSE" (only visible when running)
- **Lap**: Red accent, shows "LAP" (only visible when running)
- **Reset**: Red outline, shows "RESET" (visible when paused or stopped with laps)

#### Lap Times List
- Scrollable container (max-height: 300px)
- Each lap shows: lap number, time, and delta from previous lap
- Newest laps at top
- Clear all laps button when laps exist

## Functionality Specification

### Core Features
1. **Start/Resume**: Begin counting from current time
2. **Pause**: Stop counting, preserve current time
3. **Reset**: Stop and clear to 00:00:00.00, clear all laps
4. **Lap**: Record current time as a lap, continue running
5. **Auto-save laps**: Store in array, display in list

### User Interactions
- Click Start → Timer begins, button changes to Pause
- Click Pause → Timer stops, button changes to Resume
- Click Reset → Everything clears, returns to initial state
- Click Lap → Captures current time, adds to list with delta
- Keyboard shortcuts: Space (start/pause), R (reset), L (lap)

### Data Handling
- Time stored as milliseconds internally
- Display formatted as HH:MM:SS.ms
- Laps stored as array of objects {lapNum, time, delta}
- No persistence (in-memory only)

### Edge Cases
- Handle very long running times (hours)
- Prevent negative times
- Handle rapid button clicks (debounce)
- Empty lap list state

## Acceptance Criteria
1. Timer accurately counts time (1ms precision displayed)
2. All buttons function correctly with proper state changes
3. Lap times display correctly with deltas
4. UI is responsive and works on mobile
5. Animations are smooth (60fps)
6. Keyboard shortcuts work
7. No console errors

