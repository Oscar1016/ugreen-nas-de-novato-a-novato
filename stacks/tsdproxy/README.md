# Configuración de TSDProxy

1. Crea una carpeta `./config` en este directorio.
2. Copia `tsdproxy.example.yaml` dentro como `./config/tsdproxy.yaml`.
3. En el panel de Tailscale (*Settings → Keys*), genera una **Auth Key** (recomendado activar *Reusable*).
4. Pega esa clave dentro de `./config/authkey`.
5. Levanta el servicio desde la terminal:

```bash
docker compose up -d
```

> [!NOTE]
> El archivo `.gitignore` del repositorio ignora `config/authkey` y `config/tsdproxy.yaml` para que tus credenciales privadas nunca se suban por accidente a GitHub.
