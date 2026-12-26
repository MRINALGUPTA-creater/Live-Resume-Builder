# Live Resume Builder

A responsive, browser-based resume builder built with **HTML, CSS and vanilla JavaScript**. Enter your information in the editor and see the resume preview update instantly.

## Features

- Personal details, education, skills, projects and work experience.
- Add and remove multiple education, experience and project entries.
- Live resume preview that updates as you type.
- Three switchable layouts: Classic, Banner and Sidebar.
- Custom accent colour and font selection.
- PDF export using the browser print dialog and A4 print styles.
- Automatic saving in browser `localStorage`; data remains on the same browser and device.
- Responsive editor and preview experience for desktop and mobile.
- No frameworks, backend, build tools or package installation required.

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/MRINALGUPTA-creater/Live-Resume-Builder.git
   ```
2. Open the project folder.
3. Open `index.html` in a modern browser.

## Download as PDF

1. Click **Download PDF**.
2. In the browser print dialog, choose **Save as PDF**.
3. Select **A4** paper size. Enable background graphics if you want the selected template colours included.

## Deploy with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Once deployment finishes, the site should be available at:

   https://MRINALGUPTA-creater.github.io/Live-Resume-Builder/

## Privacy

Resume information is stored locally in the browser using `localStorage`. The app does not send resume information to a server. Clearing browser site data or using a different browser/device will not carry the saved data across.

## Project structure

```text
Live-Resume-Builder/
├── index.html
└── README.md
```

## Technologies

- HTML5
- CSS3, including responsive and print media queries
- Vanilla JavaScript
- Browser `localStorage` and `window.print()`
