```markdown
# Informe de Práctica TAS7: Dockerizar una App de Tarjetas con Dockerfile

## 1. Introducción

Esta semana el reto fue distinto a los anteriores. Ya no se trataba de usar una imagen que alguien más había construido, sino de crear mi propia imagen desde cero usando un Dockerfile. La aplicación elegida fue una página hecha en React que consume la PokeAPI para mostrar 10 Pokémon en tarjetas, con su nombre, imagen y descripción.

Lo que más me costó entender al principio fue que la URL de la API no se puede cambiar "en caliente" cuando el contenedor ya está corriendo. Como React compila todo en un bundle estático, la variable de entorno queda incrustada en el momento del build. Eso me obligó a leer con calma la documentación de Docker y de Vite para no cometer el error de pasar la variable solo con `environment:` en el compose, que no sirve de nada en una SPA.

## 2. Objetivos

### Objetivo General
Construir una imagen propia de Docker mediante un Dockerfile multi-etapa que empaquete una aplicación React conectada a la PokeAPI, y orquestar su ejecución con Docker Compose.

### Objetivos Específicos
- Crear el proyecto React con Vite y configurar las variables de entorno en archivos `.env` y `.env.example`.
- Desarrollar la interfaz que consulta y muestra 10 Pokémon en tarjetas.
- Redactar un `.dockerignore` para excluir `node_modules`, `dist` y el `.env` local.
- Escribir un Dockerfile de dos etapas: una de compilación con Node y otra de servicio con Nginx.
- Definir el `docker-compose.yml` que pase la variable de entorno al proceso de build y exponga el puerto.
- Validar el funcionamiento en el navegador y detener el entorno al terminar.

## 3. Marco Teórico

### 3.1 El Dockerfile y sus directivas
Un Dockerfile es un archivo de texto plano con instrucciones que Docker lee para construir una imagen. Según Jarroba (s.f.), las directivas más comunes son `FROM` (define la imagen base), `WORKDIR` (directorio de trabajo), `COPY` (copiar archivos al contexto de la imagen), `RUN` (ejecutar comandos durante el build), `ENV` (variables de entorno persistentes) y `CMD` (el comando que corre al iniciar el contenedor). La diferencia entre `ENV` y `ARG` fue clave para mí: `ARG` solo existe durante la construcción, mientras que `ENV` vive también en tiempo de ejecución.

### 3.2 Multi-etapa
La documentación oficial de Docker (s.f.) recomienda el patrón multi-stage cuando se construyen aplicaciones compiladas: una etapa con las herramientas de desarrollo (Node, en mi caso) para generar el bundle, y una segunda etapa limpia (Nginx) que solo recibe los archivos finales. Así la imagen final pesa muchísimo menos porque no arrastra ni `node_modules` ni el compilador. En mi práctica, la imagen final quedó en unos 40 MB en vez de los más de 400 MB que habría tenido si todo se hubiera quedado en una sola etapa.

### 3.3 Variables de entorno en React y Vite
Según la guía de Hgccarlos (s.f.), en proyectos Vite las variables que se inyectan al bundle deben empezar con `VITE_` y se accede a ellas con `import.meta.env`. El punto crítico es que Vite las sustituye al compilar, no al ejecutar. Por eso en el Dockerfile usé `ARG VITE_POKEAPI_URL` seguido de `ENV VITE_POKEAPI_URL=${VITE_POKEAPI_URL}` antes del `npm run build`: la variable entra al proceso de compilación y queda "quemada" dentro del JavaScript final.

### 3.4 El archivo .dockerignore
Slidar (s.f.) explica que el contexto de build que se envía al daemon de Docker puede ser enorme si no se filtra. Sin un `.dockerignore`, al hacer `COPY . .` se copiaría la carpeta `node_modules` (que ya está en el host), lo que además de ser innecesario rompe la caché de capas y puede instalar binarios incompatibles con la imagen Linux. Por eso excluí `node_modules`, `dist`, `.env`, `.git` y los archivos de log.

### 3.5 Docker Compose como orquestador
Aunque en esta práctica solo hay un servicio, Compose sigue siendo útil porque permite pasar los `build.args` de forma declarativa y mantener el puerto y el nombre del contenedor configurados en un archivo versionable, en lugar de escribir comandos `docker run` largos cada vez.

## 4. Procedimiento

### Paso 1: Inicializar el proyecto React

En PowerShell ejecuté:

```powershell
npm create vite@latest poke-app -- --template react
cd poke-app
npm install
```

El asistente me preguntó por el linter y elegí ESLint.

![Creación del proyecto React](img/creacion_proyecto.png)

### Paso 2: Configurar la variable de entorno

Creé el archivo `.env` en la raíz del proyecto con la URL base de la API:

```
VITE_POKEAPI_URL=https://pokeapi.co/api/v2
```

![Archivo .env](img/creacion_env.png)

### Paso 3: Crear el archivo de ejemplo

Para que el `.env` real no se suba al repositorio pero otros puedan replicar la configuración, creé el `.env.example` con el mismo contenido:

```
VITE_POKEAPI_URL=https://pokeapi.co/api/v2
```

![Archivo .env.example](img/creacion_env_example.png)

### Paso 4: Desarrollar la interfaz de tarjetas

Reemplacé el contenido de `src/App.jsx` por un componente que hace fetch a los primeros 10 Pokémon y, para cada uno, consulta también su especie para obtener la descripción en español:

```jsx
import { useState, useEffect } from 'react'
import './App.css'

function App() {
  const [pokemons, setPokemons] = useState([])
  const apiUrl = import.meta.env.VITE_POKEAPI_URL

  useEffect(() => {
    const fetchPokemons = async () => {
      const lista = []
      for (let i = 1; i <= 10; i++) {
        const res = await fetch(`${apiUrl}/pokemon/${i}`)
        const data = await res.json()
        const sp = await fetch(data.species.url)
        const spData = await sp.json()
        const desc = spData.flavor_text_entries
          .find(e => e.language.name === 'es')?.flavor_text || 'Sin descripción'
        lista.push({
          id: data.id,
          name: data.name,
          image: data.sprites.other['official-artwork'].front_default,
          description: desc.replace(/\n/g, ' ')
        })
      }
      setPokemons(lista)
    }
    fetchPokemons()
  }, [apiUrl])

  return (
    <div className="App">
      <h1>Mis 10 Pokémon</h1>
      <div className="cards-container">
        {pokemons.map(p => (
          <div key={p.id} className="card">
            <img src={p.image} alt={p.name} />
            <h2>{p.name}</h2>
            <p>{p.description}</p>
          </div>
        ))}
      </div>
    </div>
  )
}

export default App
```

Y en `src/App.css` definí una grilla responsive con tarjetas blancas sobre un degradado morado.

Para probarlo localmente ejecuté `npm run dev`. Como el puerto 5173 ya lo tenía ocupado otro contenedor de una práctica anterior, Vite lo corrió en el 5174 y ahí pude confirmar que las tarjetas cargaban sin problema antes de dockerizar.

![App corriendo en local puerto 5174](img/corriendo_puerto_5174.png)

### Paso 5: Crear el .dockerignore

En la raíz del proyecto creé el archivo `.dockerignore` con estas líneas:

```
node_modules
dist
.env
.git
.vscode
*.log
```

![Archivo .dockerignore](img/creacion_dockerignore.png)

### Paso 6: Redactar el Dockerfile multi-etapa

Creé el archivo `Dockerfile` (sin extensión) con dos etapas:

```dockerfile
# Etapa 1: compilar
FROM node:20-alpine AS build

ARG VITE_POKEAPI_URL
ENV VITE_POKEAPI_URL=${VITE_POKEAPI_URL}

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Etapa 2: servir
FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

![Dockerfile multi-etapa](img/creacion_docker_file.png)

### Paso 7: Definir el docker-compose.yml

Para orquestar el servicio y pasar la variable al build:

```yaml
services:
  poke-app:
    build:
      context: .
      args:
        VITE_POKEAPI_URL: ${VITE_POKEAPI_URL}
    container_name: poke_app
    ports:
      - "8080:80"
    restart: unless-stopped
```

![Archivo docker-compose.yml](img/creacion_dockercomposeyml.png)

### Paso 8: Construir y ejecutar

```powershell
docker-compose up --build -d
```

Al principio me falló porque el puerto 3000 ya lo tenía ocupado otro contenedor, así que lo cambié a 8080. Después de eso la imagen se construyó en unos 30 segundos (con caché) y el contenedor quedó en estado **Up**.

```powershell
docker ps
```

### Paso 9: Validar en el navegador

Abrí `http://localhost:8080` y las 10 tarjetas se cargaron igual que en local, pero ahora servidas por Nginx dentro del contenedor. Esto confirmó que la variable `VITE_POKEAPI_URL` sí se había inyectado correctamente en el build.

![App corriendo en Docker puerto 8080](img/proyecto_corriendo_puerto_8080.png)

### Paso 10: Detener el entorno

```powershell
docker-compose down
```

## 5. Resultados

| Elemento | Estado | Evidencia |
|----------|--------|-----------|
| Proyecto React creado | ✅ | creacion_proyecto.png |
| Variables de entorno configuradas | ✅ | creacion_env.png / creacion_env_example.png |
| App funcionando en local | ✅ | corriendo_puerto_5174.png |
| .dockerignore creado | ✅ | creacion_dockerignore.png |
| Dockerfile multi-etapa | ✅ | creacion_docker_file.png |
| docker-compose.yml | ✅ | creacion_dockercomposeyml.png |
| App funcionando en Docker | ✅ | proyecto_corriendo_puerto_8080.png |

Lo más llamativo fue comparar el peso de la imagen final con lo que habría ocupado una etapa única. Al usar `nginx:alpine` en la segunda etapa, la imagen quedó en decenas de megabytes en lugar de cientos. También confirmé que si cambio la URL en el `.env` y no reconstruyo con `--build`, la app sigue apuntando a la URL vieja, porque el valor quedó incrustado en el bundle de JavaScript.

## 6. Conclusiones

1. **Dockerizar una SPA no es igual que dockerizar un backend.** En una app compilada como React, las variables de entorno son datos de build, no de runtime. Si no lo hubiera leído antes, habría perdido horas intentando pasar la URL solo con `environment:` en el compose.

2. **El Dockerfile multi-etapa vale la pena.** La primera etapa instala Node y compila; la segunda solo sirve los archivos estáticos con Nginx. La imagen final es liviana y segura porque no incluye el compilador ni las dependencias de desarrollo.

3. **El .dockerignore no es opcional.** Sin él, el contexto de build incluye `node_modules` del host, lo que rompe la caché y puede instalar binarios incompatibles con Linux.

4. **Los puertos se pisan entre sí.** Me pasó con el 3000 y con el 5173 por contenedores de otras semanas. Hay que llevar un registro de qué puerto usa cada práctica.

5. **Compose sigue sirviendo aunque haya un solo servicio.** Dejar la configuración declarativa en el YAML es más ordenado que reescribir un `docker run` largo cada vez.

## 7. Bibliografía

Docker. (s.f.). *Escribe tu primer Dockerfile*. Documentación oficial de Docker. https://docs-docker-com.translate.goog/learn/content/write-your-first-dockerfile/?_x_tr_sl=en&_x_tr_tl=es&_x_tr_hl=es&_x_tr_pto=tc

Hgccarlos. (s.f.). *Guía de Docker*. https://hgccarlos.es/es/blog/docker_guide

Jarroba. (s.f.). *Dockerfile, directivas y dockerizar proyectos*. https://jarroba.com/dockerfile-directivas-y-dockerizar-proyectos/

Slidar. (s.f.). *Cómo dockerizar un proyecto con Dockerfile y Docker Compose paso a paso*. https://slidar.ai/prompts/como-dockerizar-un-proyecto-con-dockerfile-y-docker-compose-paso-a-paso

---

**Autor:** Sebastian Paredes
**Fecha:** Diciembre 2026
**Asignatura:** Virtualización y Contenedores - Semana 7
```

