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

# for amd64 architecture
ENV PATH=/usr/local/texlive/bin/x86_64-linuxmusl:${PATH}

# for arm64 architecture
ENV PATH=/usr/local/texlive/bin/aarch64-linuxmusl/:${PATH}

# hadolint ignore=DL3018
RUN apk add --no-cache perl wget tar \
  && wget -q https://tlnet.yihui.org/install-tl-unx.tar.gz \
  && tar -xf install-tl-unx.tar.gz --one-top-level --strip-components=1 \
  && install-tl-unx/install-tl -no-doc-install \
                               -no-src-install \
                               -no-interaction \
                               -scheme scheme-basic \
                               -texdir /usr/local/texlive \
                               -repository https://tlnet.yihui.org/ \
  && rm -rf install-tl-* \
  && apk del tar \
  && pdflatex --version \
  && tlmgr option repository https://tlnet.yihui.org/ \
  && tlmgr update --self && tlmgr install \
        babel-norsk \
        beamer \
        bigintcalc \
        bitset \
        booktabs \
        caption \
        datetime \
        epstopdf-pkg \
        eso-pic \
        etexcmds \
        etoolbox \
        fancyhdr \
        float \
        fmtcount \
        fontaxes \
        framed \
        geometry \
        gettitlestring \
        grfext \
        hycolor \
        hyperref \
        hyphen-norwegian \
        intcalc \
        kvdefinekeys \
        kvsetkeys \
        lastpage \
        latex-amsmath-dev \
        lato \
        letltxmacro \
        ltxcmds \
        marginnote \
        mdwtools \
        microtype \
        oberdiek \
        pdfescape \
        pdflscape \
        pdfpages \
        ragged2e \
        refcount \
        rerunfilecheck \
        sectsty \
        silence \
        stringenc \
        subfig \
        textpos \
        titlesec \
        ucs \
        uniquecounter \
        xcolor \
        xkeyval \
        zapfding

CMD ["R"]
