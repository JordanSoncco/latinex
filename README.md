<div align="center">

# LATINEX Compiler

<p><strong>English</strong> | <a href="README.es.md">Español</a></p>

**Spanish-syntax declarative markup language compiler producing native PDF-1.4 documents.**  
4-phase **PHP 8.5** compiler pipeline + Overleaf-style **Vue 3** web IDE backed by **PostgreSQL 17**, **Caddy 2.9**, and **Docker**.

<p>
  <img src="https://img.shields.io/badge/PHP-8.5-777BB4?logo=php&logoColor=white" alt="PHP 8.5" />
  <img src="https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white" alt="Vue 3" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
  <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Caddy-2.9-1F88C0?logo=caddy&logoColor=white" alt="Caddy 2.9" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F59E0B" alt="MIT License" /></a>
</p>

</div>

---

## Overview

**LATINEX** is a Spanish-language markup compiler engineered for the *Compilers* course at the **Universidad Nacional del Altiplano (UNA Puno)**. Using a clean declarative syntax (`#tag(attributes) { content }`), it compiles structured documents — sections, inline formatting, lists, tables, mathematical expressions, macros, callout boxes, and images — directly into native `%PDF-1.4` files without external LaTeX dependencies.

The platform combines a custom compiler backend with an interactive Overleaf-inspired web IDE featuring real-time diagnostics across all four compilation phases, guest mode, authenticated document persistence (up to 10 `.ltx` projects and `.jpg` assets per user), and production-ready containerization.

---

## Compiler Pipeline Architecture

```mermaid
flowchart LR
    SRC[".ltx Source Code"] --> LEX["1. Lexical Analysis<br/>Tokenizador (UTF-8 Multimode)<br/>TablaLexica (78 definitions)"]
    LEX --> SYN["2. Syntax Analysis<br/>AnalizadorSintactico<br/>22-state PDA (0–21)"]
    SYN --> SEM["3. Semantic Analysis<br/>AnalizadorSemantico (2 passes)<br/>TablaSimbolos · Errors 1500–1707"]
    SEM --> EXE["4. Execution & Emission<br/>Ejecutor · PdfGenerator<br/>Native %PDF-1.4 Output"]
    EXE --> IDE["Vue 3 Web IDE<br/>PDF Preview + 4-Phase Inspector"]
```

### Core Components

- **Multimode UTF-8 Lexer (`src/Tokenizador.php`, `src/TablaLexica.php`):** Context-aware scanner switching automatically between normal mode, attribute mode (`()`), and content mode (`{}`), backed by 78 official lexical definitions.
- **Pushdown Automaton Parser (`src/AnalizadorSintactico.php`):** Stack-based 22-state automaton (`0–21`) validating nested tags, attributes, tables, math blocks, and macros.
- **Two-Pass Semantic Analyzer (`src/AnalizadorSemantico.php`, `src/TablaSimbolos.php`):** Scoped symbol table (`MACRO`, `ETIQUETA`, `METADATO`) emitting structured error codes (`1500–1707`).
- **Native PDF-1.4 Backend (`src/Ejecutor.php`, `src/PdfGenerator.php`):** Direct `%PDF-1.4` byte-stream emitter supporting structured layout and embedded images.
- **REST API & Persistence (`api.php`, `src/Infraestructura/`):** Full pipeline endpoint supporting Guest Mode and authenticated documents via `ConexionBD`, `ServicioAutenticacion` (Argon2id + CSRF), `RepositorioDocumentos`, and `ControladorHttp`.
- **Overleaf-Style Web IDE (`public/`):** Dark-themed Vue 3 workspace with one-click command insertion, `.jpg` asset uploads, sample gallery, and collapsible **4-Phase Compiler Inspector**.

---

## Token Classification

| Code Range | Category | Examples |
| --- | --- | --- |
| `0 – 9` | `simbolo` / `operador` | `#`, `(`, `)`, `{`, `}`, `=`, `,`, `.`, `\`, `%` |
| `10 – 19` | `literal` / `especial` | Identifiers, numbers, strings `"..."`, plain text, `//` comments, `#RRGGBB`, escapes `\#` |
| `20 – 29` | `comando_estructura` | `#titulo`, `#autor`, `#fecha`, `#seccion`, `#subseccion`, `#subseccion2`, `#texto`, `#resumen`, `#indicegeneral` |
| `30 – 39` | `comando_formato` | `#fuerte`, `#cursiva`, `#subrayado`, `#resaltado` |
| `40 – 49` | `comando_datos` | `#lista`, `#imagen` |
| `50 – 59` | `comando_tabla` | `#tabla`, `#fila`, `#celda` |
| `60 – 69` | `comando_matematica` | `#superindice`, `#subindice`, `#fraccion`, `#ecuacion`, `+`, `-`, `*`, `/` |
| `70 – 79` | `comando_control` / `macro` | `#salto`, `#nuevapagina`, `#definir`, `#imprimir`, `#referencia` |
| `80 – 89` | `comando_entorno` | `#caja` |
| `90 – 109` | `atributo` | `color`, `tamaño`, `fuente_attr`, `alineacion`, `ruta`, `ancho`, `alto`, `bordes`, `fondo`, `tipo`, `numerador`, `denominador`, `id` |
| `110 – 129` | `valor_atributo` | `punto`, `numero`, `derecha`, `centro`, `justificado`, `izquierda`, `verdadero`, `falso`, `auto`, `gris`, `alerta` |
| `666 / 999` | `fin` / `error` | `T_FIN` (EOF) and `T_ERROR` (lexical error) |

---

## Project Structure

```text
latinex/
├── Dockerfile               # PHP 8.5-FPM Alpine with PDO PostgreSQL 17 and OPcache
├── docker-compose.yml       # web (Caddy 2.9) + app (PHP 8.5) + db (PostgreSQL 17)
├── api.php                  # REST endpoint for the full compiler pipeline
├── test_lexico.php          # CLI suite: 25 lexical test cases
├── test_frente1.php         # Integration suite: 31 valid + 20 negative cases (1500–1707)
├── test_auth_proyectos.php  # HTTP suite: Auth, 10-document quota, and compilation
├── deploy/                  # AWS EC2 t4g.small + Elastic IP + SSM IaC scripts (us-east-2)
├── docker/                  # Caddyfile + PostgreSQL 17 init.sql schema
├── public/
│   ├── index.html           # Overleaf-style web IDE with 4-phase collapsible inspector
│   ├── styles.css           # Dark UI theme and native modal dialogs
│   ├── app.js               # Vue 3 client (projects, .jpg uploads, PDF viewer, inspector)
│   ├── auth.php             # Register / Login / Logout with Argon2id & CSRF
│   ├── projects.php         # CRUD for up to 10 .ltx documents and images per user
│   └── api.php              # FastCGI wrapper forwarding to ../api.php
└── src/
    ├── Infraestructura/     # ConexionBD, ServicioAutenticacion, RepositorioDocumentos, ControladorHttp
    ├── TablaLexica.php      # 78 official lexical definitions
    ├── Tokenizador.php      # Multimode UTF-8 scanner/lexer
    ├── AnalizadorSintactico.php # 22-state pushdown automaton (0–21)
    ├── TablaSimbolos.php    # Scoped symbol table (MACRO, ETIQUETA, METADATO)
    ├── AnalizadorSemantico.php # Two-pass semantic validation (1500–1707)
    ├── Ejecutor.php         # Execution pass contract
    └── PdfGenerator.php     # Native %PDF-1.4 emitter
```

---

## Quick Start (Docker)

### 1. Launch the full stack

```bash
git clone https://github.com/JordanSoncco/latinex.git
cd latinex
cp .env.example .env
docker compose up -d --build
```

Open `http://localhost:8080/` in your browser.

### 2. Run the automated test suites inside PHP 8.5

```bash
docker compose exec app php -v
docker compose exec app php test_lexico.php
docker compose exec app php test_frente1.php
docker compose exec app php test_auth_proyectos.php
```

### Deployment (AWS EC2)

The `deploy/` directory includes provisioning, CloudShell deployment, update, and cleanup scripts targeting an ARM64 `t4g.small` instance with Elastic IP and AWS Systems Manager (`us-east-2`).

---

## Author & License

Academic engineering project developed for **Compilers** (Group A — Team 3) at the **Universidad Nacional del Altiplano (UNA Puno)**.  
Distributed under the **MIT** License. See [LICENSE](LICENSE) for details.
