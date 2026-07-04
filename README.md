# 3D Scatter Plot Projection

## Overview
The 3D Scatter Plot Projection project is a web-based visualization application that displays three-dimensional data points on a two-dimensional canvas. It allows users to rotate the plot along different axes and switch between Orthographic and Perspective projections. The project is developed using HTML, CSS, and JavaScript.

---

## Features

- Interactive 3D Scatter Plot
- Orthographic Projection
- Perspective Projection
- Yaw Rotation
- Pitch Rotation
- Roll Rotation
- Auto Rotation
- JSON Data Loading
- Canvas-based Rendering
- Responsive User Interface

---

## Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- HTML5 Canvas API
- JSON

---

## Project Structure

```
3D-Scatter-Plot/
│
├── index.html
├── style.css
├── script.js
├── data.json
├── README.md
└── report.pdf
```

---

## How to Run

1. Download or Clone the repository.

```
git clone https://github.com/your-username/3D-Scatter-Plot.git
```

2. Open the project folder.

3. Run using Live Server (Recommended).

4. The scatter plot will appear in your browser.

---

## Controls

| Control | Description |
|----------|-------------|
| Projection | Change between Orthographic and Perspective |
| Yaw | Rotate along Y-axis |
| Pitch | Rotate along X-axis |
| Roll | Rotate along Z-axis |
| Auto Rotate | Automatically rotates the plot |

---

## Working

1. JSON data is loaded.
2. Data points are rotated using rotation matrices.
3. Selected projection converts 3D coordinates into 2D.
4. Canvas renders every point.
5. Animation updates continuously using `requestAnimationFrame()`.

---

## Future Improvements

- Zoom In / Zoom Out
- Mouse Drag Rotation
- Axis Labels
- Grid Display
- Different Point Colors
- Dataset Upload
- Performance Optimization

---

## Author

**Prem Kumar R**

MCA (2025–2027)

25MCA029
