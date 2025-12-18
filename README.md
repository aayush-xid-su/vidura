# Vidura: Indian Cybercrime Incident Tracker (2000–2025)

[![Vercel Deployment](https://img.shields.io/badge/Vercel-Deployed-brightgreen)](https://vidura-cybercrimelibrary.vercel.app/)
[![Next.js](https://img.shields.io/badge/Next.js-15.0+-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.x-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)

## 🚀 Live Demo

[https://vidura-cybercrimelibrary.vercel.app/](https://vidura-cybercrimelibrary.vercel.app/)

## 📖 About

Vidura is a web-based application that serves as a comprehensive tracker and searchable library of reported cybersecurity incidents and cybercrimes in India from the year 2000 to 2025.

It enables users to:
- Browse historical cybercrime incidents
- Search incidents by keywords
- Filter by year, type of attack, affected sector, location, and other criteria
- View detailed reports of individual incidents

> Note: This is currently a static data snapshot. In a production environment, it can be extended with live feeds or API integrations for real-time updates.

## ✨ Features

- Full-text search across incident titles, descriptions, and sources
- Advanced filtering (year range, attack type, sector, state, etc.)
- Responsive and modern UI built with Tailwind CSS
- Fast static generation with Next.js
- Mobile-friendly design
- Clean, detailed incident cards with structured information

## 🛠️ Tech Stack

- **Framework**: Next.js (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + PostCSS
- **Deployment**: Vercel
- **Package Manager**: npm

## 📦 Installation & Local Development

```bash
# Clone the repository
git clone https://github.com/aayush-xid-su/vidura.git

# Enter the project directory
cd vidura

# Install dependencies
npm install

# Start the development server
npm run dev

# Open http://localhost:3000 in your browser to view the app.
```

## 🔨 Build & Production
``` Bash
# Build for production
npm run build

# Start production server
npm run start
```

## 📂 Project Structure
``` text
vidura/
├── public/              # Static assets and data files
├── src/
│   ├── app/             # Next.js App Router pages and layouts
│   ├── components/      # Reusable React components
│   └── lib/             # Utility functions and data processing
├── docs/                # Documentation
├── .idx/                # Dev tools / indexing
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
└── package.json
```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!
``` text 
Fork the repository
Create your feature branch (git checkout -b feature/AmazingFeature)
Commit your changes (git commit -m 'Add some AmazingFeature')
Push to the branch (git push origin feature/AmazingFeature)
Open a Pull Request

Please ensure your code follows the existing style and includes appropriate comments.
```


## 📄 License
This project is open source and available under the MIT License (or standard open-source terms if no LICENSE file is present).


## 📬 Contact & Support
For questions, suggestions, or data contributions, please contact me at aayushxidsu.11am@gmail.com
