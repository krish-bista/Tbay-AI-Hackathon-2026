# ACHELOUS demo walkthrough

ACHELOUS turns disaster reports into a searchable incident map. It won first place at the Thunder Bay AI Hackathon 2026.

[Open the interactive ACHELOUS app](https://achelous-krish.onrender.com/)

![ACHELOUS showing a world disaster map, triage totals, and the Evacuation category filter](./achelous-demo-preview.webp)

The screenshot shows the World Disasters dataset with the **Evacuation** filter selected. Report text is obscured in this preview.

1. Choose **2013 Alberta Floods** or **World Disasters**.
2. Select a report category such as **Evacuation** to narrow the incident list.
3. Select a mapped report to jump to its location, or use the map and filters to explore clusters.

The FastAPI backend classifies and geocodes reports. React and Leaflet display the results, with clustered markers and a heatmap.

This preview is available while the live app is offline. The full app runs on Render's free plan and may take about a minute to wake after inactivity.

[Project source and setup](../README.md)
