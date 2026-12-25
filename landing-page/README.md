# Dashboard landing page

A 1280 × 720 Power BI page that links to the Sales and marketing, Finance, Operations and supply chain, and HR and people dashboards, and shows whether each one's data is up to date.

![Landing page preview](preview.png)

Open `index.html` in a browser to see the hover states. It uses the styles in `../web/`, so keep the folders together. This is a design mockup, not a `.pbix` file: names, questions, dates and statuses are sample data, and the links go nowhere.

## Building it in Power BI

1. Apply `../powerbi/Helios-Dark.json`, then add four rounded rectangles: fill `#18222D`, border `#334250`, 4px corners.
2. Use buttons for Open and the page shortcuts. For separate reports, set the action to **Web URL**. **Page navigation** only works within one report.
3. Set the Open button's hover state to fill `#FFCD11`, text `#111820`.
4. Make each 14-day strip a small column chart with axes and gridlines off, coloured by status.
5. Load each dashboard's refresh history into a small table (Power Automate or the Power BI REST API), and refresh this page after the others.

## Highlight colour

The hover state is CAT yellow. The dark theme in this repo uses CAT orange `#F2994A` as its highlight; yellow is used here because orange already means "Late" on this page.
