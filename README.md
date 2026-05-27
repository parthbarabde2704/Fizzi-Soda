# 🥤 Fizzi — Soda for Gutsy People

A bold and vibrant **interactive product landing page** for Fizzi, a modern prebiotic soda brand. Built with Next.js, Three.js, React Three Fiber, GSAP, and powered by **Prismic CMS** for content management.

🔗 **Live Demo:** [https://fizzi-soda-nine.vercel.app](https://fizzi-soda-nine.vercel.app)

---

## 📸 Preview

> *(Add a screenshot or GIF of the project here)*

---

## 📌 About the Project

Fizzi is a high-energy, scroll-driven product showcase designed around the Fizzi soda brand — _"Soda Perfected."_ The page features a 3D interactive soda can, lively animations, flavor selectors, and gut-health-focused product storytelling — all with content managed via Prismic's headless CMS and Slice Machine.

> 3-5g sugar. 9g fiber. 5 delicious flavors.

---

## ✨ Features

- 🥫 **Interactive 3D soda can** rendered in the browser using Three.js & React Three Fiber
- 🎬 **Scroll-triggered animations** with GSAP + `@gsap/react`
- 🎨 **Dynamic flavor switcher** — switch between 5 flavors with smooth transitions
- 📦 **Prismic CMS integration** — content fully managed with Prismic Slice Machine
- 🌐 **Next.js App Router** — server-side rendering and optimized performance
- 💅 **Tailwind CSS** styling with clean, responsive layout
- 🗄️ **Zustand** for lightweight global state management
- 📱 Fully responsive across all screen sizes

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Next.js 14** | React framework with App Router & SSR |
| **TypeScript** | Type-safe development |
| **Three.js** | 3D rendering engine |
| **React Three Fiber** | React renderer for Three.js |
| **@react-three/drei** | Three.js helpers and utilities |
| **GSAP + @gsap/react** | Scroll-based animations |
| **Prismic CMS** | Headless CMS for content & slices |
| **Slice Machine** | Prismic's component-based content modeling tool |
| **Zustand** | Global state management |
| **Tailwind CSS** | Utility-first CSS framework |
| **Vercel** | Hosting and deployment |

---

## 📁 Project Structure

```
Fizzi-Soda/
├── customtypes/
│   └── page/               # Prismic custom type definitions
├── public/                 # Static assets (images, 3D models)
├── src/
│   ├── app/                # Next.js App Router pages
│   ├── components/         # Reusable UI components
│   ├── slices/             # Prismic Slice components
│   └── lib/                # Prismic client & utilities
├── .eslintrc.json
├── .prettierrc
├── next.config.mjs
├── package.json
├── prismicio-types.d.ts    # Auto-generated Prismic types
├── set-up-content.ts       # Prismic content seeding script
├── slicemachine.config.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) v18 or higher
- npm
- A [Prismic](https://prismic.io) account (free)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/parthbarabde2704/Fizzi-Soda.git
   cd Fizzi-Soda
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   Create a `.env.local` file in the root:

   ```env
   NEXT_PUBLIC_PRISMIC_ENVIRONMENT=your-prismic-repo-name
   ```

4. **Seed Prismic content** *(optional — populates your Prismic repo with starter content)*

   ```bash
   npm run set-up-content
   ```

5. **Start the development server**

   ```bash
   npm run dev
   ```

   This starts both Next.js (`localhost:3000`) and Slice Machine (`localhost:9999`) concurrently.

---

## 🧩 Prismic & Slice Machine

This project uses [Prismic](https://prismic.io) as a headless CMS with [Slice Machine](https://prismic.io/docs/slice-machine) for component-based content modeling.

To open the Slice Machine UI:

```bash
npm run slicemachine
```

Visit [http://localhost:9999](http://localhost:9999) to manage slices and content types.

---

## 🌐 Deployment

Deployed on **Vercel** with automatic deployments on every push to `main`.

To deploy your own copy:

1. Push the repo to GitHub.
2. Go to [vercel.com](https://vercel.com) → **Add New Project** → import the repo.
3. Add your `NEXT_PUBLIC_PRISMIC_ENVIRONMENT` environment variable in Vercel project settings.
4. Click **Deploy** — Vercel auto-detects Next.js.

---

## 📄 License

This project is licensed under the **Apache-2.0 License** — see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Parth Barabde**
- GitHub: [@parthbarabde2704](https://github.com/parthbarabde2704)
- Live Project: [fizzi-soda-nine.vercel.app](https://fizzi-soda-nine.vercel.app)

---

> ⭐ If you liked this project, give it a star on GitHub!
