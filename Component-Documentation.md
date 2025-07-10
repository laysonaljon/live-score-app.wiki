## Component Documentation

### FilterBar Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Displays filter buttons with counts; supports collapsing on mobile screens.               |
| **Props**         | - `activeFilter` (string): currently selected filter<br>- `filterCounts` (object): counts per filter<br>- `onFilterChange` (function): called when filter changes |
| **Behavior**      | - Shows filters: All, Result, Live, Upcoming<br>- Collapsible on screens < 1024px<br>- Calls `onFilterChange` when filter clicked |
| **Styling**       | Uses styled-components; responsive layout; toggle button with chevron icons               |
| **Testing Focus** | - Render all filters and counts<br>- Verify `onFilterChange` callback on click            |


### MatchCard Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Shows match details: teams, scores, competition, country, and live status indicators      |
| **Props**         | - `match` (object): match data including teams, scores, status, timestamps                |
| **Behavior**      | - Displays uppercase country and competition<br>- Shows status (FT, HT, live minute, etc.)<br>- Displays scores or zeros depending on status |
| **Styling**       | Styled with styled-components; theme-aware colors; conditional styles for live/upcoming   |
| **Testing Focus** | - Render team names, competition, country<br>- Correct status and score display           |


### ThemeToggle Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Button to toggle between light and dark themes                                           |
| **Props**         | - `isDarkMode` (boolean): current theme mode<br>- `toggleTheme` (function): toggle handler |
| **Behavior**      | - Shows sun icon if dark mode active<br>- Shows moon icon if light mode<br>- Calls `toggleTheme` on click |
| **Styling**       | Circular button styled with styled-components; smooth transitions; theme colors           |
| **Testing Focus** | - Correct icon based on `isDarkMode`<br>- Calls toggle function on click                  |


## General Notes

- All components use **styled-components** for styling and theme support.  
- Components are written in **TypeScript** for type safety.  
- Wrap components in `ThemeProvider` with your theme when rendering or testing.  
- Accessibility attributes like `aria-label` and `aria-expanded` are used for better usability and testability.


