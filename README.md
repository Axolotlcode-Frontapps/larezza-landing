<img src="./src/assets/images/logo.svg" alt="Larezza" width="300">

# Larezza Landing Page
Empresa encargada a la experiencia de belleza que combina tecnologia estetica y tecnicas manuales expertas

## Requisitos
- Node.js >= 22
- Bun >= 1.0 

## Instalación
```bash
# Clonar el repositorio
git clone https://github.com/Axolotlcode-Frontapps/larezza-landing
cd larezza-landing

# Instalar dependencias
bun install

# Iniciar desarrollo
bun run dev
```

## Scripts Disponibles
- `dev`: inicia servidor de desarrollo (http://localhost:4321)
- `build`: genera la versión de producción en `dist/`
- `preview`: sirve el build localmente para testing
- `lint` / `lint:fix`: revisa (y corrige) el código con Biome
- `format` / `format:fix`: revisa (y aplica) el formato con Biome
- `prepare`: configura los git hooks con Husky

## Stack Tecnológico

### Core
- **Astro 5.x**: Framework principal, build estático
- **React 19**: Para componentes interactivos (carruseles)
- **TypeScript**: Tipado estático
- **TailwindCSS 4.x**: Framework de CSS utility-first (vía `@tailwindcss/vite`)
- **GSAP + ScrollTrigger**: Animaciones al hacer scroll

### UI & Components
- **shadcn/ui**: Biblioteca de componentes reutilizables
- **Radix UI**: Componentes primitivos accesibles
- **Embla Carousel**: Carruseles de servicios con autoplay
- **Lucide React**: Iconos modernos
- **Class Variance Authority**: Gestión de variantes de componentes

### Herramientas de Desarrollo
- **Biome**: Linter y formateador de código (reemplazo de ESLint + Prettier)
- **Husky**: Git hooks para automatización
- **lint-staged**: Ejecuta Biome solo en archivos staged
- **czg / cz-git**: Commits estandarizados con gitmoji (`cz.config.mjs`)

### Containerización
- **Docker**: Build con Bun y servido con nginx en el puerto 8080

## Estructura del Proyecto
```text
/
├── public/                 # favicon
├── src
│   ├── assets/             # imágenes e iconos
│   ├── layouts/
│   │   └── layout.astro    # HTML base: header, footer y botón de WhatsApp
│   ├── lib/
│   │   ├── config.ts       # marca, descripción y número de WhatsApp
│   │   └── utils.ts        # cn()
│   ├── pages/
│   │   └── index.astro     # única página: compone las secciones
│   ├── styles/
│   │   └── app.css         # tema Tailwind, tokens y animaciones
│   └── ui
│       ├── home/           # secciones de la landing (Hero, Services, Schedule, ...)
│       └── shared/         # componentes reutilizables (shadcn, header, footer, cards)
├── Dockerfile
└── package.json
```

## Desarrollo

### Crear Nuevos Componentes
- Componentes reutilizables (incluidos los de shadcn/ui) van en `src/ui/shared/`
- Secciones de página van en `src/ui/home/` (o `src/ui/[page-name]/` para nuevas páginas)

### Agregar Nuevas Páginas
1. Crea un archivo `.astro` en `src/pages/`
2. Usa `src/layouts/layout.astro` para estructura consistente
3. Importa componentes desde `src/ui/` (alias `@/` → `src/`)

### Estilos
- TailwindCSS 4 configurado como plugin de Vite
- Tema, tokens y animaciones globales en `src/styles/app.css`
- Cada sección usa estilos scoped con `@reference "@/styles/app.css"` y `@apply`

### Formulario de Contacto
El formulario de la sección "Agenda" (`src/ui/home/Schedule.astro`) valida los campos en el cliente y abre WhatsApp con un mensaje prellenado al número definido en `config.whatsappNumber`. No requiere backend.

## Workflow de Git

```bash
# Hacer commits con gitmoji
bunx czg

# Los hooks automáticamente ejecutan:
# - pre-commit: Biome lint en archivos staged (lint-staged)
# - prepare-commit-msg: build de producción
```

## Despliegue

### Estático
```bash
bun run build
# Archivos generados en dist/
```

### Docker
```bash
docker build -t larezza-landing .
docker run -p 8080:8080 larezza-landing
```

## Configuración Adicional

### Datos del Sitio
Marca, descripción y número de WhatsApp en `src/lib/config.ts`.

### Personalizaciones
- **Astro**: `astro.config.ts`
- **TailwindCSS**: Ver configuración en Vite plugins
- **TypeScript**: `tsconfig.json`
- **Biome**: `biome.json`

## Recursos
- [Documentación de Astro](https://docs.astro.build/)
- [shadcn/ui](https://ui.shadcn.com/)
- [TailwindCSS](https://tailwindcss.com/docs)
- [Biome](https://biomejs.dev/)


