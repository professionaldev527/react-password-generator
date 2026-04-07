# React Password Generator 🔐

A fast, interactive, and responsive Password Generator application built using **React**, **Vite**, and **Tailwind CSS**. This tool allows users to generate strong, secure, and random passwords by customizing various parameters such as length, numbers, and special characters.

## 🚀 Features

- **Customizable Length:** Easily adjust the password length using a range slider.
- **Character Toggles:** Choose to include or exclude uppercase letters, lowercase letters, numbers, and special symbols.
- **One-Click Copy:** Convenient "Copy to Clipboard" functionality using React `useRef` for a smooth user experience.
- **Real-time Updates:** The generated password updates instantly as you tweak the settings.
- **Responsive & Modern UI:** Beautifully styled with Tailwind CSS, ensuring it looks great on both desktop and mobile devices.

## 🛠️ Tech Stack

- **Core Framework:** [React](https://reactjs.org/) (Leveraging Hooks like `useState`, `useEffect`, `useCallback`, and `useRef`)
- **Build Tool:** [Vite](https://vitejs.dev/) (For lightning-fast Hot Module Replacement and optimized production builds)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Linting:** [ESLint](https://eslint.org/)

## 📂 Project Structure

```text
react-password-generator/
├── public/                 # Static assets
├── src/                    # Main React application code
│   ├── App.jsx             # Main component handling the generator logic
│   ├── main.jsx            # React application entry point
│   └── index.css           # Global styles and Tailwind imports
├── .eslintrc.cjs           # ESLint configuration
├── index.html              # HTML template
├── package.json            # Project metadata and dependencies
├── postcss.config.js       # PostCSS configuration for Tailwind
├── tailwind.config.js      # Tailwind CSS configuration
└── vite.config.js          # Vite configuration
