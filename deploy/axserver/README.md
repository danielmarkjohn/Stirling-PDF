# AX Server deployment

This Compose project runs Stirling PDF at `http://192.168.0.82/pdf/`. It uses the pinned upstream server image from the [Stirling PDF Docker registry](https://docs.stirlingpdf.com/Server/Install/Docker/). The fork is retained locally for source review and future changes. If you build a custom image from this fork, replace the image reference in `compose.yaml` with that image.

Run from this directory:

```bash
sudo docker compose up -d
sudo docker compose ps
curl -f http://127.0.0.1:8092/pdf/api/v1/info/status
```

The container binds only to loopback. AX Core's Nginx `/pdf/` route sends requests to port `8092` without removing the prefix. Keep `SYSTEM_ROOTURIPATH=/pdf` in sync with that route. After the first start, open `/pdf/`, complete the administrator setup wizard, and restart the container if prompted.

The named volumes retain configuration, user files, logs, custom files, pipelines, and OCR language data. Back up at least the `configs`, `storage`, and `custom-files` volumes before upgrading. To update, change the pinned image tag, then run `sudo docker compose pull && sudo docker compose up -d`.
