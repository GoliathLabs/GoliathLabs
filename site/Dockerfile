# The site as an image: Hugo renders it, nginx serves the result as a
# non-root user on port 8080.
FROM ghcr.io/gohugoio/hugo:v0.172.3@sha256:9a16babd604d23ada7858b9171a4d7d9c5c74c468c71548ba84ef6f4a8b7c050 AS build

# The address the site is built for. The default is the real site; the
# copy on GitHub Pages sets its own (.github/workflows/site.yml).
ARG HUGO_BASEURL=https://felix-golatofski.de/

COPY --chown=hugo:hugo . /project
RUN hugo build --gc --minify --panicOnWarning --baseURL "$HUGO_BASEURL"

# Only the rendered files, for "--target static --output type=local".
FROM scratch AS static
COPY --from=build /project/public /

# The mainline branch of nginx (odd minor versions): it gets fixes first.
FROM docker.io/nginx/nginx-unprivileged:1.31.11-alpine-slim@sha256:9a8911e851d2d43483d4972312b9b46da6f05afb5ac5d28e77ddcf0710d829dc

# The base only carries ca-certificates-bundle, which still holds roots Mozilla
# has removed; the ca-certificates package regenerates the store without them.
# The upgrade brings in fixes published after the base was built (the nightly
# run in .github/workflows/site.yml rebuilds when there are any).
USER root
RUN apk upgrade --no-cache && apk add --no-cache ca-certificates
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /project/public /usr/share/nginx/html
