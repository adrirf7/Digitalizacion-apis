# Sistema de Gestión de Indicadores de Digitalización y Sostenibilidad

## 📋 Descripción del Proyecto

Aplicación web desarrollada con **Astro** y **Tailwind CSS** para la gestión integral de indicadores relacionados con la **digitalización** y **sostenibilidad** empresarial. La plataforma permite consultar, crear, editar y eliminar indicadores, además de visualizar información agregada y análisis de datos.

## 🎯 Propósito

Esta plataforma proporciona una herramienta centralizada y eficiente para el seguimiento de indicadores relacionados con:
- **Sostenibilidad Ambiental**: Emisiones de CO₂, consumo energético, gestión de residuos, uso de recursos renovables
- **Transformación Digital**: Adopción tecnológica, automatización de procesos, ciberseguridad, capacitación digital

## ✨ Características Principales

### 1. Página Principal (Index)
- Presentación descriptiva del proyecto
- Contexto sobre digitalización y sostenibilidad
- Visión empresarial y valores
- Navegación intuitiva a las diferentes secciones

### 2. Gestión de Indicadores (`/indicadores`)
- **Listado completo** de indicadores con tarjetas visuales
- **Filtros múltiples**:
  - Por tipo (Sostenibilidad, Digitalización, Energía, etc.)
  - Por rango de fechas (fecha inicio y fecha fin)
- **Visualización de resumen** con totales por tipo
- **Modal de detalle**: Ver información completa de cada indicador
- **Edición en modal**: Actualizar indicadores existentes
- **Eliminación**: Borrar indicadores con confirmación

### 3. Crear Nuevo Indicador (`/nuevo-indicador`)
- Formulario completo con validaciones
- Campos: Nombre, Tipo, Valor, Unidad, Categoría, Fecha, Descripción
- Validación en cliente antes de enviar a la API
- Mensajes de éxito/error
- Consejos y guías de ayuda

### 4. Galería de Imágenes (`/galeria`)
- 12 imágenes relacionadas con digitalización y sostenibilidad
- Filtros por categoría
- Modal de imagen ampliada con navegación
- Navegación con teclado (flechas y ESC)

## 🚀 Tecnologías Utilizadas

- **Astro 5.16.15**: Framework web moderno
- **Tailwind CSS 4.1.18**: Framework CSS utility-first
- **TypeScript**: Para tipado estático en scripts
- **API REST**: Consumo de API en `https://localhost:7215/api/Indicadores`

## 📡 Endpoints de la API Utilizados

```
GET    /api/indicadores                    - Listar todos los indicadores
GET    /api/indicadores/{id}               - Obtener un indicador específico
GET    /api/indicadores/tipo/{tipo}        - Filtrar por tipo
GET    /api/indicadores/fecha-rango        - Filtrar por rango de fechas
GET    /api/indicadores/total-por-tipo     - Resumen de totales por tipo
POST   /api/indicadores                    - Crear nuevo indicador
PUT    /api/indicadores/{id}               - Actualizar indicador
DELETE /api/indicadores/{id}               - Eliminar indicador
```

## 📂 Estructura del Proyecto

```
/
├── public/                       # Archivos públicos estáticos
├── src/
│   ├── assets/                   # Recursos (imágenes, fuentes)
│   ├── components/
│   │   ├── Navbar.astro         # Barra de navegación
│   │   ├── Footer.astro         # Pie de página
│   │   └── Welcome.astro        # Componente de bienvenida
│   ├── layouts/
│   │   └── Layout.astro         # Layout principal con Tailwind
│   ├── pages/
│   │   ├── index.astro          # Página principal descriptiva
│   │   ├── indicadores.astro    # Listado y gestión de indicadores
│   │   ├── nuevo-indicador.astro # Formulario de creación
│   │   └── galeria.astro        # Galería de imágenes
│   └── styles/
│       └── global.css           # Estilos globales con Tailwind
├── astro.config.mjs             # Configuración de Astro
├── tailwind.config.js           # Configuración de Tailwind (si existe)
├── tsconfig.json                # Configuración de TypeScript
└── package.json                 # Dependencias del proyecto
```

## 🛠️ Instalación y Configuración

### Requisitos Previos
- Node.js (versión 18 o superior)
- npm o yarn
- API REST funcionando en `https://localhost:7215`

### Pasos de Instalación

1. **Clonar o descargar el proyecto**
   ```bash
   cd c:\ADRIAN\Digitalizacion-apis
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Iniciar el servidor de desarrollo**
   ```bash
   npm run dev
   ```

4. **Abrir en el navegador**
   ```
   http://localhost:4321
   ```

## 📜 Comandos Disponibles

| Comando              | Acción                                           |
| :------------------- | :----------------------------------------------- |
| `npm install`        | Instala las dependencias                         |
| `npm run dev`        | Inicia servidor de desarrollo en `localhost:4321` |
| `npm run build`      | Construye el sitio para producción en `./dist/`  |
| `npm run preview`    | Previsualiza la versión de producción           |

## 🎨 Funcionalidades Implementadas

### ✅ Requisitos Cumplidos

- [x] Página principal descriptiva con contexto del proyecto
- [x] Relación empresa con digitalización y sostenibilidad
- [x] Interfaz de consulta de indicadores con listado
- [x] Dos filtros distintos (tipo y rango de fechas)
- [x] Edición de indicadores existentes (modal)
- [x] Eliminación de indicadores con confirmación
- [x] Formulario de alta de nuevos indicadores
- [x] Validación de datos en el formulario
- [x] Interfaz de modificación (PUT) en modal
- [x] Vista de resumen con modal de detalle
- [x] Información agregada de la API (total por tipo)
- [x] Galería de imágenes temáticas
- [x] Diseño responsive con Tailwind CSS
- [x] Navegación coherente entre páginas

## 🔐 Consideraciones de Seguridad

- La API utiliza HTTPS (localhost:7215)
- Las validaciones se realizan tanto en cliente como en servidor
- Los mensajes de error son informativos pero no exponen detalles técnicos

## 🎓 Notas de Desarrollo

### API REST
Asegúrate de que la API esté funcionando en `https://localhost:7215/api/Indicadores` antes de usar la aplicación. Si la API no está disponible, verás mensajes de error apropiados.

### Certificados SSL
Si experimentas problemas con certificados SSL en desarrollo, es normal con `localhost` usando HTTPS. Asegúrate de aceptar el certificado en el navegador o configura la API para usar HTTP en desarrollo.

### Imágenes de la Galería
Las imágenes de la galería utilizan Unsplash para demostración. En producción, deberías usar tu propio repositorio de imágenes.

## 📞 Soporte y Contacto

Para consultas sobre el proyecto:
- Email: info@indicadores.com
- Teléfono: +34 900 000 000

## 📄 Licencia

Proyecto educativo - 2026

---

**Desarrollado con ❤️ usando Astro y Tailwind CSS**
