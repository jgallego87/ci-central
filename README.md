# ci-central

Plantilla reutilizable para los servicios Node.js de la organización. El workflow central prepara el entorno, construye la imagen local, bloquea hallazgos CRITICAL con Trivy y solo después publica etiquetas SHA y `latest` en GHCR.

## Uso desde un servicio

```yaml
jobs:
  ci:
    permissions:
      contents: read
      packages: write
    uses: jgallego87/ci-central/.github/workflows/secure-container.yml@main
    with:
      image-name: api-demo
    secrets:
      registry-token: ${{ secrets.GITHUB_TOKEN }}
```

El servicio necesita un `Dockerfile` en la raíz y un `package-lock.json`. El token `GITHUB_TOKEN` del servicio recibe `packages: write` en el workflow llamador. Para reutilizarlo entre organizaciones, hay que conceder acceso al repositorio consumidor en Settings → Actions → General del repositorio central.

La composite action llama a `actions/checkout`, configura Node 22, cachea `~/.npm` usando el hash del lockfile y ejecuta `npm ci`. Los fallos de instalación o de Trivy detienen el job antes del login/publicación.
