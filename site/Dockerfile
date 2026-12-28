# The site as an image: Hugo renders it, nginx serves the result as a
# non-root user on port 8080.
FROM ghcr.io/gohugoio/hugo:v0.173.1@sha256:de8d15c3cdc2b0b595e83231d8d0bc4ca741516e57fdd5c41a0988ab258ae227 AS build

# The address the site is built for. The default is the real site; the
# copy on GitHub Pages sets its own (.github/workflows/site.yml).
ARG HUGO_BASEURL=https://felix-golatofski.de/

COPY --chown=hugo:hugo . /project
RUN hugo build --gc --minify --panicOnWarning --baseURL "$HUGO_BASEURL"

# Only the rendered files, for "--target static --output type=local".
FROM scratch AS static
COPY --from=build /project/public /

# The mainline branch of nginx (odd minor versions): it gets fixes first.
FROM docker.io/nginx/nginx-unprivileged:1.31.11-alpine-slim@sha256:41186d0f4620ce732fbd36d2119ddc33df5b8e608cebbda849bf46ffbbfa2eaa

# The base only carries ca-certificates-bundle, which still holds roots Mozilla
# has removed; the ca-certificates package regenerates the store without them.
# The upgrade brings in fixes published after the base was built (the nightly
# run in .github/workflows/site.yml rebuilds when there are any).
USER root
RUN apk upgrade --no-cache && apk add --no-cache ca-certificates
USER 101

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /project/public /usr/share/nginx/html
