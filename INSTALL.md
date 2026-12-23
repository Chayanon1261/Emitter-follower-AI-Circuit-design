# Installation & Usage Guide (`INSTALL.md`)

This project is a **zero-dependency** single-page web application (`index.html`). No Node.js, npm, or build tools are required.

---

## Option 1: Run Directly in Your Browser (Fastest)

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```
2. Double-click `index.html` to open it in Chrome, Edge, Firefox, or Safari.

---

## Option 2: Run with a Local Web Server

### Using Python 3
```bash
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

### Using VS Code Live Server
1. Open the project folder in Visual Studio Code.
2. Install the **Live Server** extension (by Ritwick Dey).
3. Right-click `index.html` and choose **Open with Live Server**.

---

## Option 3: Deploy on GitHub Pages (For Assignment Submission)

1. Create a new public repository on [GitHub](https://github.com/new) (e.g., `lw6-work8-emitter-follower`).
2. Upload `index.html`, `README.md`, and `INSTALL.md` to the `main` branch (via web upload or `git push`):
   ```bash
   git init
   git add index.html README.md INSTALL.md
   git commit -m "Add LW6 Work 8 Emitter Follower & AI Circuit Designer"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo-name>.git
   git push -u origin main
   ```
3. Go to your repository on GitHub $\rightarrow$ **Settings** $\rightarrow$ **Pages**.
4. Under **Build and deployment**, select **Deploy from a branch** $\rightarrow$ Branch: `main`, Folder: `/ (root)` $\rightarrow$ click **Save**.
5. Wait ~1 minute and your live site will be available at:
   ```text
   https://<your-username>.github.io/<your-repo-name>/
   ```

---

## Requirements

- Any modern web browser (Chrome, Edge, Firefox, Safari) with JavaScript enabled.
- Works 100% offline.
