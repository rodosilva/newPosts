+++
date = '2026-12-01T10:00:00-05:00'
title = 'Probando el MCP Toolkit de Docker'
+++

## Objetivo

Esta nota es una **prueba de extremo a extremo**: verificar que un agente de IA (OpenCode) puede leer y escribir en mi vault de Obsidian a través del **MCP Toolkit de Docker Desktop**, sin tener acceso directo al sistema de archivos.

Si estás leyendo esto dentro de Obsidian, la prueba fue un éxito. ✅

## La cadena de conexión

```mermaid
flowchart LR
    A[Agente / OpenCode] -->|MCP protocol| B[MCP Toolkit<br/>Docker Desktop]
    B -->|contenedor obsidian-mcp| C[Obsidian<br/>Local REST API]
    C -->|127.0.0.1:27124| D[(Vault<br/>de Obsidian)]
```

Cada eslabón cumple una función distinta:

| Componente | Rol |
|---|---|
| **OpenCode / Agente** | Cliente MCP. Descubre herramientas y las invoca. |
| **MCP Toolkit (Docker Desktop)** | Gateway que ejecuta y expone los servidores MCP en contenedores. |
| **obsidian-mcp** | Servidor MCP que traduce llamadas a la API REST de Obsidian. |
| **Local REST API (plugin)** | Escucha en `https://127.0.0.1:27124` y opera sobre el vault. |
| **Vault** | Los archivos `.md` reales, con carpetas, enlaces y metadatos. |

## Por qué usar Docker de por medio

- **Aislamiento**: el servidor MCP corre en su contenedor, no en mi máquina directamente.
- **Portabilidad**: la misma configuración funciona en cualquier equipo con Docker Desktop.
- **Gestión de secretos**: la `API Key` del plugin se guarda como secreto del MCP Toolkit, no en texto plano dentro de la configuración del agente.
- **Descubrimiento**: el gateway expone las herramientas con un esquema que el agente entiende sin configuración manual.

## Herramientas MCP disponibles

El servidor expone estas operaciones sobre el vault:

| Herramienta | Para qué sirve |
|---|---|
| `obsidian_list_files_in_vault` | Lista la raíz del vault. |
| `obsidian_list_files_in_dir` | Lista el contenido de una carpeta. |
| `obsidian_get_file_contents` | Lee una nota concreta. |
| `obsidian_batch_get_file_contents` | Lee varias notas de una vez. |
| `obsidian_simple_search` | Búsqueda de texto en todo el vault. |
| `obsidian_complex_search` | Búsqueda avanzada con JsonLogic (tags, rutas, regex...). |
| `obsidian_append_content` | Crea una nota o añade contenido al final. |
| `obsidian_patch_content` | Inserta contenido bajo un heading, bloque o campo de frontmatter. |
| `obsidian_delete_file` | Borra un archivo o carpeta (requiere confirmación). |
| `obsidian_get_periodic_note` | Nota diaria/semanal/mensual actual. |
| `obsidian_get_recent_periodic_notes` | Últimas notas periódicas. |
| `obsidian_get_recent_changes` | Archivos modificados recientemente. |

## La prueba, paso a paso

1. **Listar la raíz del vault** con `obsidian_list_files_in_vault`. Devolvió las carpetas reales, entre ellas:
   - `Docker-Runtime`, `Kubernetes-Administrator-CKA`, `Terraform-Associate`
   - `Gitlab-CICD`, `GitOps-CertifiedAssociate`, `Jenkins-Basics`
   - `Obsidian-RestAPI&MCPServer`, `cheatSheet-Docker`, `cheatSheet-Git`
   - `README.md` y `deployPosts.sh`

2. **Leer una nota existente** (`README.md` y `Obsidian-RestAPI&MCPServer/index.md`) para respetar el estilo del vault: frontmatter TOML con `date` y `title`.

3. **Escribir esta nota** con `obsidian_append_content` usando la ruta `Probando el MCP Toolkit de Docker.md`.

4. **Verificar** volviendo a leer el archivo y comprobando que aparece en la raíz del vault.

## Cómo reproducirlo

```text
1. Instalar el plugin "Local REST API with MCP" en Obsidian.
2. Copiar la API Key desde Configuración → Local REST API with MCP.
3. En Docker Desktop → MCP Toolkit, añadir el servidor de Obsidian
   y configurar la API Key como secreto.
4. Activar el servidor y permitir que el agente use sus herramientas.
5. Probar: listar el vault, leer una nota y crear una nueva.
```

## Notas de seguridad

- La API Key da **control total** sobre el vault: no debe compartirse ni subirse al repositorio.
- El plugin escucha en `localhost`, así que no queda expuesto a la red por defecto.
- Las operaciones destructivas (`delete_file`) exigen `confirm: true`, lo que evita borrados accidentales.
- El contenedor MCP solo necesita ver el endpoint REST; no requiere montar el vault como volumen.

## Conclusión

La conexión funciona en ambos sentidos: el agente puede **leer** el estado del vault y **escribir** en él usando las mismas convenciones que ya uso manualmente en Obsidian. Esta nota es la evidencia.
