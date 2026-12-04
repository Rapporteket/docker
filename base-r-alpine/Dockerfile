FROM pandoc/minimal:3.14.0 AS pandoc-source

FROM rhub/r-minimal:4.6.1

COPY --from=pandoc-source /usr/local/bin/pandoc /usr/local/bin/pandoc

ENV LC_ALL=nb_NO.UTF-8
ENV LANG=nb_NO.UTF-8

ARG TARGETARCH

# hadolint ignore=DL3018
RUN --mount=type=secret,id=github_pat \
  apk add --no-cache --upgrade musl-utils busybox busybox-binsh ssl_client \
  && installr -d \
     -t "cmake libuv-dev icu-dev libpng-dev fontconfig-dev freetype-dev fribidi-dev harfbuzz-dev libxml2-dev libx11-dev mariadb-dev curl-dev git cairo-dev" \
     -a "mariadb-connector-c-dev libuv fontconfig harfbuzz fribidi libxml2 cairo harfbuzz-icu font-liberation mariadb-client" \
           bookdown \
           bslib \
           Cairo \
           DBI \
           digest \
           dplyr \
           DT \
           ggplot2 \
           jsonlite \
           kableExtra \
           knitr \
           logger \
           plotly \
           qicharts2 \
           readr \
           remotes \
           rlang \
           RMariaDB \
           rmarkdown \
           rpivotTable \
           sendmailR \
           shiny \
           shinyalert \
           shinyjs \
           sship \
           tidyr \
  && GITHUB_PAT="$(cat /run/secrets/github_pat 2>/dev/null || true)" R -e "remotes::install_github('Rapporteket/rapbase')"

CMD ["R"]
