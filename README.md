# ci-central

Repositorio central de CI de la empresa (TP Integrador, Curso Avanzado de CI/CD).

Contiene las plantillas que todos los microservicios consumen, para no copiar y pegar YAML en cada repo (principio DRY).

| Archivo | Qué es |
| --- | --- |
| `setup-ambiente/action.yml` | Composite Action: checkout, Node.js y caché de dependencias npm con `actions/cache`. |
| `.github/workflows/docker-ci.yml` | Workflow reutilizable (`workflow_call`): build local de la imagen, escaneo con Trivy (falla ante CVEs `CRITICAL`) y publicación en GHCR con etiqueta del Git SHA. |

## Cómo se usa desde un microservicio

```yaml
jobs:
  ci:
    uses: ynunezgon/ci-central/.github/workflows/docker-ci.yml@main
    permissions:
      contents: read
      packages: write
    with:
      image_name: mi-servicio
```

Ejemplo real: [api-demo](https://github.com/ynunezgon/api-demo).
