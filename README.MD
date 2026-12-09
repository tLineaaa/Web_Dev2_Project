# ACME Dashboard Project

A full-stack project built with Next.js.

The project is based on the ACME Dashboard application and serves as a practical exercise in modern web development, including frontend development, application structure, database integration, and authentication.

## Live Demo

[View the deployed application](https://web-dev2-project-e08alykbm-linea17.vercel.app/)

### Demo Login

Login credentials to access the application:
- **Email:** user@nextmail.com
- **Password:** 123456

These credentials are provided for demonstration and evaluation purposes.

## Project Structure

The actual Next.js application is located inside the nextjs-dashboard/ directory.

```text
Web_Dev2_Project/
│
├── nextjs-dashboard/   # Main Next.js application
│   ├── app/
│   ├── public/
│   ├── package.json
│   └── ...
│
└── README.md           # Project documentation
```

## Technologies Used

- Next.js – React framework for building the web application
- React – Library for building user interfaces
- TypeScript – Type-safe JavaScript development
- Tailwind CSS – Utility-first CSS framework for styling
- Supabase – Database and backend integration
- NextAuth.js – Authentication
- Zod – Data validation

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- pnpm
- Git

### Installation

1. Clone the repository:

```bash
git clone https://github.com/tLineaaa/Web_Dev2_Project.git
```

2. Navigate to the application directory:
```bash
cd Web_Dev2_Project/nextjs-dashboard
```

3. Install the dependencies:
```bash
pnpm install
```

### Environment Variables

Create a `.env.local` file in the `nextjs-dashboard/` directory and add the environment variables required by the application.

Note: Database and authentication services may require additional configuration.

### Start the Development Server

Start the local development server:

```bash
pnpm run dev
```

Open http://localhost:3000 in your browser to view the application.

The development server supports hot reloading, so changes to the source code are reflected automatically.

## Use of AI
ChatGPT was used during the project to assist with debugging code and overcoming unexpected obstacles. It was also used to gain a deeper understanding of topics introduced during the project.

In addition, ChatGPT was used in the preparation of the project documentation.