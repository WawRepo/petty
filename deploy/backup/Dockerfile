# A nightly backup job image: pg_dump piped through age (run it on a schedule, e.g. a cron job or a Kubernetes CronJob).
# postgres:16-alpine has neither age nor an openssl CLI, and installing at run time
# would make every backup depend on the internet. Small and pinned. CI rebuilds it when this folder
# changes and monthly (.github/workflows/backup-image.yml, PETTY-365); to build your own:
#   make backup-image     (linux/amd64 and linux/arm64: an arm64-only image once stopped the backup, PETTY-61)
FROM alpine:3.25@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc
# apk upgrade: Alpine can fix a package before the pinned base image has it, as with zlib 1.4 (PETTY-433).
RUN apk upgrade --no-cache && apk add --no-cache postgresql16-client age
USER 70:70
