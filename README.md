The page is a single profile card. On a wide screen it uses two columns: identity on the left, skills and work on the right. On a narrow screen the layout stacks into one column so it still works on a phone.

Light and dark mode is controlled by a toggle. The page stores the choice in localStorage. On the next visit it reuses that choice. If nothing is saved, it follows the device’s light or dark setting. Colors come from CSS variables on data-theme, so the whole card switches together.

Each skill is a button. Clicking React.js, Python, or Node.js updates the text under the skills and marks the selected skill.

Selected work uses two tabs, Billzzyy and RoleCraft. Clicking a tab replaces the project panel with that project’s summary and points.

Copy email copies abidavidjames739@gmail.com to the clipboard and shows a confirmation under the buttons. If the browser blocks the clipboard API, it falls back to a hidden textarea copy.

The left side also shows the current Chennai time and links to the portfolio, GitHub, and LinkedIn.
