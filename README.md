Christmas Tree
A simple static website project that can be opened and run locally in a
web browser.
Project Structure
christmas-tree-main/
├── assets/       # Images, stylesheets, scripts, and other project assets
├── .nojekyll     # Prevents GitHub Pages from processing the site with Jekyll
├── index.html    # Main website page
└── README.md     # Project documentation
Run Locally
This project has an index.html file and does not require a Node.js
setup to preview as a static website.
Option 1: VS Code Live Server
1. Open the christmas-tree-main folder in Visual Studio Code.
2. Install the Live Server extension by Ritwick Dey if it is not
   already installed.
3. In the Explorer, right-click index.html.
4. Select Open with Live Server.
5. Your browser should open the local website (usually at
   http://127.0.0.1:5500).
Option 2: Python HTTP Server
1. Open a terminal in the christmas-tree-main folder.
2. Run:
   py -m http.server 5500
3. Open http://localhost:5500 in your browser.
4. To stop the server, return to the terminal and press Ctrl + C.
Requirements
- A modern web browser.
- For the Live Server method: Visual Studio Code and the Live Server
  extension.
- For the Python method: Python installed and available through the
  py command.
Notes
- Open the project folder, not just the individual HTML file, so
  relative paths to files in assets/ resolve correctly.
- Keep the assets/ folder in its existing location unless you also
  update the paths that reference it.
- No npm install or npm run command is required for the basic
  static-site preview.
