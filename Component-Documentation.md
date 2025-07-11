# FilterBar Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Displays filter buttons with counts; supports collapsing on mobile screens.               |
| **Props**         | - `activeFilter` (string): currently selected filter<br>- `filterCounts` (object): counts per filter<br>- `onFilterChange` (function): called when filter changes |
| **Behavior**      | - Shows filters: All, Result, Live, Upcoming<br>- Collapsible on screens narrower than 1024px<br>- Toggle button expands/collapses filters on mobile<br>- Calls `onFilterChange` when a filter is clicked |
| **Styling**       | Uses styled-components; responsive layout; toggle button with animated chevron icons for collapse/expand |
| **Accessibility** | Toggle button uses `aria-expanded` and `aria-label` to indicate collapse state and purpose |
| **Testing Focus** | - Render all filters and counts<br>- Verify `onFilterChange` callback on filter click<br>- Verify toggle button visibility and functionality on mobile<br>- Check accessibility attributes (`aria-expanded`, `aria-label`) on toggle button |


# MatchCard Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Shows match details: teams, scores, competition, country, and live status indicators      |
| **Props**         | - `match` (object): match data including teams, scores, status, timestamps                |
| **Behavior**      | - Displays uppercase country and competition<br>- Shows status (FT, HT, live minute, etc.)<br>- Displays scores or zeros depending on status |
| **Styling**       | Styled with styled-components; theme-aware colors; conditional styles for live/upcoming   |
| **Testing Focus** | - Render team names, competition, country<br>- Correct status and score display           |


# ThemeToggle Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Button to toggle between light and dark themes                                           |
| **Props**         | - `isDarkMode` (boolean): current theme mode<br>- `toggleTheme` (function): toggle handler |
| **Behavior**      | - Shows sun icon if dark mode active<br>- Shows moon icon if light mode<br>- Calls `toggleTheme` on click |
| **Styling**       | Circular button styled with styled-components; smooth transitions; theme colors           |
| **Testing Focus** | - Correct icon based on `isDarkMode`<br>- Calls toggle function on click                  |

---

## Header Component

| Aspect            | Details                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------|
| **Purpose**       | Displays the application title and a theme toggle button                                  |
| **Props**         | - `isDarkMode` (boolean): current theme mode<br>- `toggleTheme` (function): toggle handler |
| **Behavior**      | - Shows the title "Live Score"<br>- Renders the `ThemeToggle` component<br>- Calls `toggleTheme` when toggle button is clicked |
| **Styling**       | Uses styled-components; flex layout with space between title and toggle; responsive font sizes and spacing |
| **Accessibility** | Theme toggle button includes accessible name (aria-label) for screen readers             |
| **Testing Focus** | - Renders the title text<br>- Renders the theme toggle button<br>- Calls `toggleTheme` on toggle button click |

---

# General Notes

- All components use **styled-components** for styling and theme support.  
- Components are written in **TypeScript** for type safety.  
- Wrap components in `ThemeProvider` with the theme when rendering or testing.  
- Accessibility attributes like `aria-label` and `aria-expanded` are used for better usability and testability.


