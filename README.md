<p align="center">
  <img src="assets/banner-regexp-bootcamp.svg" alt="Bootcamp RegExp - De Zero a Hero" width="100%">
</p>

# 🎯 Bootcamp de Expresiones Regulares

> **De Zero a Hero en 8 semanas** | 4 horas semanales | 32 horas totales

## 📋 Descripción

Domina las **expresiones regulares (RegExp)** desde los fundamentos hasta técnicas avanzadas. Este bootcamp te llevará de no saber nada sobre regex a poder crear patrones complejos para validación, extracción y manipulación de texto.

<!-- uso-ia:inicio -->
## 🤖 Uso de IA e integridad académica

> [!IMPORTANT]
> **Puedes usar IA, pero es obligatorio declararla y citarla.** Toda entrega incluye un archivo
> `USO-IA.md`, también si no usaste IA. Sin esa declaración, la entrega no se evalúa. Ocultar el uso de
> IA se trata como plagio.

- 📜 [Política de uso de IA](docs/uso-de-ia.md): qué se declara, cómo se cita y cómo afecta la evaluación.
- 📝 [Plantilla `USO-IA.md`](docs/plantillas/USO-IA.md): cópiala en cada entrega.

Este material se elaboró con asistencia de IA generativa. El historial de commits registra la participación de Claude (Anthropic). El autor del bootcamp responde por su contenido.
<!-- uso-ia:fin -->

## 🗓️ Temario

| Semana | Tema                      | Descripción                                       |
| :----: | ------------------------- | ------------------------------------------------- |
|   01   | **Fundamentos**           | Literales, metacaracteres básicos (`.`, `^`, `$`) |
|   02   | **Clases de Caracteres**  | `[abc]`, `[^abc]`, `\d`, `\w`, `\s` y más         |
|   03   | **Cuantificadores**       | `*`, `+`, `?`, `{n,m}`, greedy vs lazy            |
|   04   | **Grupos y Capturas**     | `()`, `(?:)`, backreferences `\1`                 |
|   05   | **Lookahead/Lookbehind**  | `(?=)`, `(?!)`, `(?<=)`, `(?<!)`                  |
|   06   | **Flags y Modificadores** | `g`, `i`, `m`, `s`, `u`                           |
|   07   | **Patrones Avanzados**    | Optimización y rendimiento                        |
|   08   | **Proyecto Final**        | Casos reales y aplicaciones prácticas             |

## 📁 Estructura del Proyecto

```
bc-regexp/
├── Dockerfile                # Node.js + Python en contenedor
├── docker-compose.yml        # Servicios: js, python
├── 📂 assets/                # Recursos globales (imágenes, SVGs)
├── 📂 scripts/               # Scripts wrapper para ejecutar soluciones
├── 📂 _docs/                 # Documentación general
├── 📂 _scripts/              # Scripts de utilidad
└── 📂 bootcamp/
    └── 📂 week-XX-tema_principal/
        ├── 📂 0-assets/       # Recursos de la semana
        ├── 📂 1-teoria/       # Contenido teórico
        ├── 📂 2-ejercicios/   # Ejercicios prácticos
        ├── 📂 3-proyecto/     # Mini-proyecto semanal
        ├── 📂 4-resursos/     # Enlaces externos
        └── 📂 5-glosario/     # Términos y definiciones
```

## 🛠️ Herramientas Recomendadas

| Herramienta | Descripción                     | Enlace                               |
| ----------- | ------------------------------- | ------------------------------------ |
| regex101    | Tester online (soporta JS y Python) | [regex101.com](https://regex101.com) |
| RegExr      | Visualizador interactivo        | [regexr.com](https://regexr.com)     |
| Debuggex    | Diagramas de flujo              | [debuggex.com](https://debuggex.com) |

## 💻 Lenguajes Soportados

Elige el lenguaje con el que te sientas más cómodo:

| Lenguaje   | Módulo/Métodos            | Teoría                                                |
| ---------- | ------------------------- | ----------------------------------------------------- |
| JavaScript | `test()`, `match()`, etc. | [Métodos JS](bootcamp/week-01-fundamentos_y_metacaracteres/1-teoria/02-metodos-javascript.md) |
| Python     | `re.search()`, `re.sub()` | [Métodos Python](bootcamp/week-01-fundamentos_y_metacaracteres/1-teoria/03-metodos-python.md) |

La sintaxis de las expresiones regulares es la misma en ambos lenguajes. Solo cambian los métodos usados para aplicarlas.

## 🚀 Cómo Empezar

### Opción A: Con Docker (recomendado)

Sin instalar Node.js ni Python. Solo necesitas Docker.

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/tu-usuario/bc-regexp.git
   cd bc-regexp
   ```

2. **Construye la imagen**

   ```bash
   docker compose build
   ```

3. **Ejecuta las soluciones**

   ```bash
   # JavaScript
   docker compose run --rm js bootcamp/week-01-fundamentos_y_metacaracteres/3-proyecto/solucion-proyecto-01.js

   # Python
   docker compose run --rm python bootcamp/week-01-fundamentos_y_metacaracteres/3-proyecto/solucion-proyecto-01.py
   ```

   O usa los scripts wrapper:

   ```bash
   ./scripts/ejecutar-js.sh bootcamp/week-01.../solucion-proyecto-01.js
   ./scripts/ejecutar-py.sh bootcamp/week-01.../solucion-proyecto-01.py
   ```

### Opción B: Instalación local

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/tu-usuario/bc-regexp.git
   cd bc-regexp
   ```

2. **Navega a la semana actual**

   ```bash
   cd bootcamp/week-01-fundamentos_y_metacaracteres
   ```

3. **Sigue el orden sugerido**
   - Lee la teoría en `1-teoria/`
   - Practica con los ejercicios en `2-ejercicios/`
   - Aplica lo aprendido en `3-proyecto/`

## 📊 Distribución Semanal (4 horas)

```
┌─────────────────────────────────────────────┐
│  📖 Teoría          │████████░░░░│  1 hora  │
│  💻 Ejercicios      │████████████████░░░░│  2 horas │
│  🔨 Mini-proyecto   │████████░░░░│  1 hora  │
└─────────────────────────────────────────────┘
```

## 🎓 Requisitos Previos

- Conocimientos básicos de programación (JavaScript o Python)
- Editor de código (VS Code recomendado)
- [Docker](https://docs.docker.com/get-docker/) (recomendado) o Node.js / Python instalado localmente
- Ganas de aprender 💪

## 📝 Licencia

Este proyecto está bajo la Licencia MIT.

---

<p align="center">
  <strong>¿Listo para dominar las expresiones regulares?</strong><br>
  <code>/^Comienza.*ahora$/</code>
</p>
