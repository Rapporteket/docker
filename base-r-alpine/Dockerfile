FROM pandoc/minimal:3.14.0 AS pandoc-source

FROM rhub/r-minimal:4.6.1

COPY --from=pandoc-source /usr/local/bin/pandoc /usr/local/bin/pandoc

ENV LC_ALL=nb_NO.UTF-8
ENV LANG=nb_NO.UTF-8

ARG TARGETARCH

RUN --mount=type=secret,id=github_pat,env=GITHUB_PAT \
    apk upgrade --no-cache && \
    installr -d \
     -t "cmake libuv-dev icu-dev libpng-dev fontconfig-dev freetype-dev fribidi-dev harfbuzz-dev libxml2-dev libx11-dev mariadb-dev curl-dev git cairo-dev" \
     -a "mariadb-connector-c-dev libuv fontconfig harfbuzz fribidi libxml2 cairo harfbuzz-icu font-liberation mariadb-client" \
           binom \
           bookdown \
           bslib \
           Cairo \
           DBI \
           digest \
           dplyr \
           DT \
           forcats \
           ggplot2 \
           janitor \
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
           shinycssloaders \
           shinyjs \
           shinyWidgets \
           sship \
           tidyr \
           Rapporteket/rapbase && \
           R -e "library(rapbase)"

CMD ["R"]
