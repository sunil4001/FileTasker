FileTasker (File-Based CRUD App)

A simple Node.js + Express.js + EJS + TailwindCSS project that allows you to create, view, and edit text-based tasks stored as files.

🚀 Features

📂 Create Tasks: Add new tasks with a title and details (stored as .txt files).

📖 Read Tasks: Open and view the content of any saved task.

✏️ Edit Task Name: Rename existing task files.

🎨 Modern UI: Styled using TailwindCSS for a clean and responsive interface.

🛠️ Tech Stack

Backend: Node.js, Express.js

Templating Engine: EJS

Styling: TailwindCSS (via CDN)

File Storage: Native fs module (saves tasks as .txt files inside /files folder)

📂 Project Structure
project-folder/
│── files/              # Stores task text files
│── views/              # EJS templates (index, show, edit)
│── public/             # (Optional) static assets
│── server.js           # Main Express server
│── package.json

⚡ Installation & Setup

Clone the repository:

git clone https://github.com/your-username/task-manager.git
cd task-manager


Install dependencies:

npm install


Create a files directory (if not already present):

mkdir files


Start the development server:

node server.js


Server will run at 👉 http://localhost:3000
