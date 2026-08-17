# React Contact Form

## Description

A responsive, modern contact form built with React to demonstrate efficient form state management and validation. This project utilizes the `useForm` hook from `react-hook-form` to minimize unnecessary re-renders and handles strict schema-based validation using `zod`. The UI is styled with a clean, high-contrast glassmorphism aesthetic using pure CSS.

## Features

- **Efficient State Management:** Uses `react-hook-form` to handle inputs as uncontrolled components, boosting performance.
- **Robust Validation:** Schema validation powered by `zod` ensures names are provided, messages are not empty, and emails follow the correct format.
- **Modern UI:** Features a sleek glassmorphism design with a slate-and-blue color palette optimized for text readability.
- **Responsive:** Scales perfectly on both mobile and desktop screens.

## Technologies Used

- React (scaffolded with Vite)
- React Hook Form
- Zod (Schema Validation)
- CSS3 (Flexbox, Backdrop-filter, Gradients)

## Getting Started

### Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Clone this repository or download the project folder.
2. Open your terminal and navigate to the project directory:
   ```bash
   cd contact-form-app

   ```

Install the required dependencies:

```bash
npm install
```

Running the App
Start the development server:

```bash
npm run dev
```

Open your browser and visit the local URL provided in your terminal (usually http://localhost:5173) to view the form.

Project Structure
**src/ContactForm.jsx:** The main component containing the form logic, Zod schema, and UI structure.

**src/ContactForm.css:** All the styling, including the page wrapper gradient and the frosted glass effects.

**src/App.jsx:** The root component that renders the contact form.
