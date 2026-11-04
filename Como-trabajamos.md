# 🔁 Cómo trabajamos

Trabajamos con **Scrum**: al final de cada sprint hay revisión y demo con el Product Owner, y se publica una versión.

## Una historia, tres partes

Cada historia grande se divide en partes que avanzan **en paralelo**, unidas por un **contrato**: los nombres y las firmas que el back promete y las pantallas usan.

```mermaid
flowchart LR
    M[Issue madre<br>con el contrato] --> B[Back<br>acciones y validaciones]
    M --> C[Consulta<br>lo que lee la pantalla]
    M --> F[Pantallas<br>Livewire]
    B --> P([Prueba de la<br>historia completa])
    C --> P
    F --> P
```

## Del código a develop

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "develop"}}}%%
gitGraph
    commit id: "develop"
    branch feature-HUxx
    checkout feature-HUxx
    commit id: "test"
    commit id: "feat"
    checkout develop
    merge feature-HUxx id: "PR aprobado"
    commit id: "version del sprint"
```

| Paso | Cómo |
|---|---|
| 🌿 **Rama** | `feature/HUxx-nombre` o `fix/...`, desde `develop` |
| ✍️ **Commits** | `tipo(área): descripción (#issue)` |
| 🔍 **Pull request** | hacia `develop`, con `Closes #issue` |
| 🤝 **Prueba cruzada** | otro integrante prueba el PR y lo aprueba |
| 🤖 **GitHub Actions** | corre todas las pruebas contra MySQL 8 real en cada PR |
| 🚀 **Versión** | `main` se publica en el servidor de pruebas, una versión por sprint |

## Reglas que cuidamos

- 🔒 **Solo datos de prueba** fuera del servidor de la institución (Ley 25.326).
- 🗝️ **Nada de claves** en el repositorio ni en los chats. GitHub frena un push si detecta una.
- ♿ **Accesible y para celular:** 360 px, teclado y contraste.
- 🛡️ **La base también controla:** cupo, lista de espera, acreditación y auditoría se validan en MySQL además de en la aplicación.
