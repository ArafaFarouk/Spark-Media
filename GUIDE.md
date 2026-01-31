# How to Manage Your Website

## 1. Updating Content

### Text Changes
All content is located directly in the `.html` files. You can open these files with any text editor (Notepad, VS Code, etc.).
- **Home Page**: `index.html`
- **About Us**: `about.html`
- **Services**: `services.html`
- **Portfolio**: `portfolio.html`
- **Contact**: `contact.html`

Look for the text you want to change between the tags (e.g., `<h1>Your Text Here</h1>`) and edit it.

### Image Changes
To replace images:
1. Place your new images in the `assets/images` folder.
2. In the HTML file, find the `<img>` tag and update the `src` attribute.
   Example: Change `<img src="assets/images/logo.png">` to `<img src="assets/images/new-logo.png">`.

## 2. Adding New Projects to Portfolio
1. Open `portfolio.html`.
2. Find the `<div class="work-grid">` section.
3. Copy an existing "Project" block (start at `<div class="work-item">` and end at `</div>`).
4. Paste it after the last project.
5. Update the Image `src`, Project Title (`<h4>`), and Description (`<p>`).

## 3. Deployment
To make the website live on the internet, upload all the files and folders (index.html, css, js, assets, etc.) to your web hosting provider (e.g., GoDaddy, Bluehost) using their File Manager or FTP.

## 4. Customizing Colors
To change the orange brand color:
1. Open `css/style.css`.
2. Find `:root` at the very top.
3. Change `--primary-color: #FF5722;` to your desired color code.
