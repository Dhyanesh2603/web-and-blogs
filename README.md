# Web & Blogs

Monorepo of frontend web applications, editorial blogs, and static showcase sites.

## Projects

| Directory | Project | Stack | Live URL | Description |
| :--- | :--- | :--- | :--- | :--- |
| [`ggblog/`](./ggblog) | GGBlog | React 19, TypeScript, Vite | [ggblog-inky.vercel.app](https://ggblog-inky.vercel.app) | Serialized web novel and reading platform with a DOCX chapter parser and writer studio. |
| [`personal-blog/`](./personal-blog) | Personal Editorial Blog | HTML, CSS, Vanilla JS | [siddarthsanthosh.vercel.app](https://siddarthsanthosh.vercel.app) | Dependency-free multi-page editorial blog and personal site. |
| [`thewatercrew/`](./thewatercrew) | The Water Crew | React 19, TypeScript, Tailwind CSS v4, Framer Motion | [thewatercrew.vercel.app](https://thewatercrew.vercel.app) | Marine hydrodynamics and environmental remediation showcase built with VIT research labs. |

## Local Development

For React/Vite projects (`ggblog/` or `thewatercrew/`):

```bash
cd ggblog   # or cd thewatercrew
npm install
npm run dev
```

For `personal-blog/`, open `personal-blog/index.html` in a browser or serve the directory with any static HTTP server.
