<!-- Projekt.md - Shopware6 - START -->
# Docker Stack: Shopware 6 (WSC Standard Stack)

Selbst gehosteter Shopware-6-Shop auf Basis des offiziellen `ghcr.io/shopware/docker-base`-Images.

## Services
- **app**: Shopware (nginx + PHP-FPM, Port 8000), Traefik-Einstieg
- **scheduler**: `scheduled-task:run` (zyklisch via --time-limit)
- **worker**: `messenger:consume async low_priority` (failed -> SQL)
- **opensearch**: OpenSearch 3 (Produktsuche)
- **redis-cache**: Sessions/Locks/Object-Cache (volatile-lru)
- **redis-messenger**: Message-Queues (noeviction)
- **sql**: MariaDB 11.4
- **backup-helper**: idle alpine, Ziel fuer das Ofelia-Datei-Backup

## Integrationen (zentrale Stacks)
- **Traefik**: Routing/TLS via `traefik_proxy_network`
- **Autoheal**: `autoheal=true` auf app/opensearch/redis×2/sql (mit Healthcheck)
- **Ofelia**: Shopware-Wartungs-Cronjobs (app) + Datei-Backup (backup-helper)
- **shyim/docker-backup**: DB-Backup (Label auf sql)

## Shopware-Konfiguration
`configs/shopware/z-shopware.yaml` ist die Stack-spezifische Shopware-Config
(Redis/Messenger/OpenSearch). Sie muss in den Shopware-Projektcode unter
`config/packages/` deployed werden.

## Doku
<https://developer.shopware.com/docs/guides/hosting/installation-updates/docker.html>
<!-- Projekt.md - Shopware6 - ENDE -->
