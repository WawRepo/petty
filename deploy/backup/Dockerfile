# A nightly backup job image: pg_dump piped through age (run it on a schedule, e.g. a cron job or a Kubernetes CronJob).
# postgres:16-alpine has neither age nor an openssl CLI, and installing at run time
# would make every backup depend on the internet. Small and pinned. CI rebuilds it when this folder
# changes and monthly (.github/workflows/backup-image.yml, PETTY-365); to build your own:
#   make backup-image     (linux/amd64 and linux/arm64: an arm64-only image once stopped the backup, PETTY-61)
FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
# apk upgrade: Alpine can fix a package before the pinned base image has it, as with zlib 1.4 (PETTY-433).
RUN apk upgrade --no-cache && apk add --no-cache postgresql16-client age
USER 70:70
