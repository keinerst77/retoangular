# 🚗 Sistema de Recaudos de Vehículos - Frontend Angular

Sistema de consulta y visualización de recaudos de vehículos desarrollado en Angular 20.

## 📋 Descripción

Aplicación frontend que permite consultar, filtrar y generar reportes mensuales de recaudos de vehículos. Se conecta a una API REST backend para obtener los datos almacenados en SQL Server.

## 🛠 Tecnologías

**Frontend**
- Angular 20.3.0 - Framework principal
- TypeScript 5.9.2 - Lenguaje de programación
- RxJS 7.8.0 - Programación reactiva
- Angular Forms - Manejo de formularios
- Angular SSR - Server-Side Rendering
- Express 5.1.0 - Servidor Node.js

## 📂 Estructura del Proyecto

```
retoangular/
├── src/
│   └── app/
│       ├── components/
│       │   ├── recaudos-grid/          # Componente de tabla de datos
│       │   │   ├── recaudos-grid.component.ts
│       │   │   ├── recaudos-grid.component.html
│       │   │   └── recaudos-grid.component.css
│       │   └── reporte-mensual/        # Componente de reporte mensual
│       │       ├── reporte-mensual.component.ts
│       │       ├── reporte-mensual.component.html
│       │       └── reporte-mensual.component.css
│       ├── services/
│       │   └── recaudo.service.ts      # Servicio HTTP para API
│       ├── models/
│       │   └── recaudo.model.ts        # Modelos de datos
│       ├── app.component.ts            # Componente principal
│       ├── app.component.html
│       ├── app.config.ts
│       └── app.routes.ts
├── package.json
├── angular.json
└── tsconfig.json
```

## 🚀 Instalación y Configuración

### Prerrequisitos

- **Node.js** 20.x o superior - [Descargar aquí](https://nodejs.org/)
- **npm** 10.x o superior (incluido con Node.js)
- **Angular CLI** 20.x
- **Git** - [Descargar aquí](https://git-scm.com/)
- **Backend API** corriendo en `http://localhost:5187` (ver [repositorio backend](https://github.com/keinerst7/retokeiner.git))

### 1. Clonar el Repositorio

```bash
git clone https://github.com/keinerst77/retoangular.git
cd retoangular
```

### 2. Configuración del Frontend (Angular)

#### 2.1 Instalar dependencias

```bash
npm install
```

#### 2.2 Verificar configuración de API

El archivo `src/app/services/recaudo.service.ts` ya está configurado para apuntar a:

```typescript
private apiUrl = 'http://localhost:5187/api/Recaudos';
```

Si tu backend corre en otro puerto, actualiza esta URL en:
- `src/app/services/recaudo.service.ts`
- `src/app/components/reporte-mensual/reporte-mensual.component.ts`

#### 2.3 Ejecutar el frontend

**Modo Desarrollo:**
```bash
npm start
```

O con Angular CLI:
```bash
ng serve
```

La aplicación estará disponible en: **http://localhost:4200**

**Modo Producción:**
```bash
npm run build
```

Los archivos compilados estarán en la carpeta `dist/`.

## 📖 Uso de la Aplicación

### 1. Consultar Datos Brutos

1. Asegúrate de que el backend esté corriendo en `http://localhost:5187`
2. Abre la aplicación Angular: `http://localhost:4200`
3. Por defecto verás la vista "Datos Brutos"
4. Usa los filtros por Estación, Sentido o Categoría
5. Los datos se filtran automáticamente al escribir
6. Navega entre páginas usando los botones de paginación

### 2. Ver Reporte Mensual

1. Click en el botón **"Reporte Mensual"**
2. Selecciona **Año** y **Mes**
3. El reporte se genera automáticamente mostrando:
   - Tabla agrupada por estación y fecha
   - Totales por estación
   - Totales generales

## 🧪 Probar la Aplicación

### Verificar que el backend esté corriendo

1. Abre el navegador en: `http://localhost:5187/swagger/index.html`
2. Si no hay datos, ejecuta: `POST /api/Recaudos/importar`

### Verificar el frontend

1. Abre el navegador en: `http://localhost:4200`
2. Revisa la consola del navegador (F12) para ver posibles errores

## 🐛 Solución de Problemas

### Error de conexión a la API

**Error:** Cannot connect to backend / CORS policy blocked

**Solución:**
- Verifica que el backend esté corriendo en el puerto 5187
- El archivo `Program.cs` del backend debe tener CORS configurado para `http://localhost:4200`
- Revisa la consola del navegador (F12) para más detalles

### No se muestran datos en Angular

**Solución:**
1. Verifica que el backend esté corriendo
2. Importa datos con `POST /api/Recaudos/importar` desde Swagger
3. Revisa la consola del navegador (F12) para errores
4. Verifica que la URL de la API sea correcta en `recaudo.service.ts`

### Error: Port 4200 is already in use

**Solución:**

```bash
# Usar otro puerto
ng serve --port 4201
```

### Error al ejecutar npm install

**Solución:**

```bash
# Limpiar caché
npm cache clean --force

# Eliminar node_modules
rm -rf node_modules package-lock.json

# Reinstalar
npm install
```

## 📝 Scripts Disponibles

```bash
npm start                          # Inicia servidor de desarrollo (ng serve)
npm run build                      # Compila para producción
npm run watch                      # Compila en modo watch
npm test                           # Ejecuta pruebas unitarias
npm run serve:ssr:reto-angular    # Ejecuta con SSR
```

## 🔗 Repositorio Backend

Para que esta aplicación funcione correctamente, necesitas el backend corriendo:

- **Repositorio:** [https://github.com/keinerst7/retokeiner.git](https://github.com/keinerst7/retokeiner.git)
- **Backend API:** `http://localhost:5187`
- **Swagger UI:** `http://localhost:5187/swagger/index.html`

Sigue las instrucciones de instalación del backend antes de usar esta aplicación.

## 🌐 URLs Importantes

- **Aplicación Angular:** http://localhost:4200
- **Backend API:** http://localhost:5187
- **Swagger:** http://localhost:5187/swagger/index.html

## 📝 Notas Importantes

- La aplicación requiere que el backend esté corriendo
- Los datos se obtienen mediante paginación (50 registros por página)
- El reporte mensual ejecuta la agrupación en el servidor
- Asegúrate de tener datos importados antes de usar la aplicación

## 👨‍💻 Desarrollado por

**Keiner Arenas**

Para el reto de F2X
