FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04 AS broken

RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get install -y --no-install-recommends r-base gdebi-core curl gnupg \
    && curl -fsSL https://rstudio.org/download/latest/stable/server/jammy/rstudio-server-latest-amd64.deb -o /tmp/rstudio-server.deb \
    && gpg --keyserver hkps://keys.openpgp.org --recv-keys 51C0B5BB19F92D60 \
    && gpg --verify /tmp/rstudio-server.deb \
    && gdebi -n /tmp/rstudio-server.deb \
    && rm -f /tmp/rstudio-server.deb \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash rstudio

RUN printf "auth-none=1\nserver-user=rstudio\n" >> /etc/rstudio/rserver.conf

ENV USER=rstudio

FROM broken AS fixed

COPY --from=caddy:2-alpine /usr/bin/caddy /usr/bin/caddy
COPY Caddyfile /etc/caddy/Caddyfile
