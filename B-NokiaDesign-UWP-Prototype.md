# NokiaDesign UWP Prototype

# B. NokiaDesign UWP App — Design & Development Log

## 1. Project Kickoff
- **Goal:** Prototype a UWP app for Windows 10 Mobile (SDK 14393) with futuristic design and live site parsing.
- **Sections:** Information, Research, Network, Chronology.
- **Special UI:** Futuristic (radial) menu, not standard SplitView.
- **Source:** https://nokiadesignarchive.aalto.fi/

---

## 2. Initial UWP Project Setup
- Created empty UWP solution and project files.
- Targeted WinSDK 14393 for Windows 10 Mobile compatibility.
- Added dependencies (HtmlAgilityPack for parsing).
- Scaffolded MainPage with navigation and four section pages.

---

## 3. Basic Navigation
- Used SplitView for initial menu with buttons for each section.
- Each button navigated to a corresponding page.

---

## 4. Site Parsing Prototype
- Implemented basic HTML parsing on Research page using HttpClient + HtmlAgilityPack.
- Displayed content from https://nokiadesignarchive.aalto.fi/.

---

## 5. Futuristic Radial Menu
- Replaced SplitView with custom RadialMenu UserControl (XAML + C#).
- Arranged navigation buttons in a circle, toggled by a central button.
- Styled buttons with custom XAML for a glassy, modern look.
- Wired up navigation to all four sections.

---

## 6. ParserHelper Refactor
- Moved all parsing logic to ParserHelper.cs for modularity.
- Exposed ParseSiteAsync(url, type) for flexible, reusable parsing.
- Each page now calls ParserHelper with its relevant URL:
    - **Information:** https://nokiadesignarchive.aalto.fi/about.html
    - **Research:** https://nokiadesignarchive.aalto.fi/ & /research.html
    - **Network:** https://nokiadesignarchive.aalto.fi/index.html
    - **Chronology:** https://nokiadesignarchive.aalto.fi/timeline.html
- Displayed parsed content dynamically in each page’s UI.

---

## 7. Next Steps & Suggestions
- Further UI polish (animations, effects, branding).
- Advanced parsing/formatting or offline caching.
- More robust error handling and user feedback.

---

## 8. Credits
- Developed with Cascade AI pair programming.
- All code and design decisions are documented in this file.

---

*End of export. For further changes, continue the chat and re-export as needed.*

Jun, 22 2025 
