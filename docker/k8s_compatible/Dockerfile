# syntax=docker/dockerfile:1.7
FROM mambaorg/micromamba:2.0.3

# ---------------------------------------------------------------------------
# 1) Persist network settings into ~/.mambarc (auto-loaded by every
#    micromamba call — no --rc-file flag, no ARG expansion to get wrong).
# ---------------------------------------------------------------------------
RUN micromamba config append channels conda-forge \
 && micromamba config append channels bioconda \
 && micromamba config set channel_priority strict \
 && micromamba config set remote_max_retries 15 \
 && micromamba config set remote_backoff_factor 2 \
 && micromamba config set remote_connect_timeout_secs 60 \
 && micromamba config set remote_read_timeout_secs 300 \
 && micromamba config set fetch_threads 2 \
 && micromamba config list

# ---------------------------------------------------------------------------
# 2) Create the env in several small solves.
#    - each RUN is a cached layer, so a failure only redoes the last group
#    - the pkgs cache mount means retries reuse downloaded archives
#    - do NOT run `micromamba clean --all` here: it would empty that cache
#    - no `-c r` (that's what pulled the slow r43 channel packages)
# ---------------------------------------------------------------------------
RUN --mount=type=cache,target=/opt/conda/pkgs \
    micromamba create -y -n h3_final python=3.9 r-base r-rmarkdown

RUN --mount=type=cache,target=/opt/conda/pkgs \
    micromamba install -y -n h3_final \
        rpy2 scikit-learn keras tensorflow scanpy \
        plotly python-kaleido tenacity graphviz

RUN --mount=type=cache,target=/opt/conda/pkgs \
    micromamba install -y -n h3_final \
        r-seurat r-clue r-coda.base r-ggpubr r-viridis r-magrittr \
        r-dplyr r-nnls r-tictoc r-bisquerna r-extraDistr r-MASS \
        r-EPIC r-fmsb r-ggfortify r-see r-WGCNA r-wgcna

RUN --mount=type=cache,target=/opt/conda/pkgs \
    micromamba install -y -n h3_final \
        bioconductor-complexheatmap bioconductor-mofa2 bioconductor-toast \
        bioconductor-omicade4 bioconductor-viper bioconductor-ADImpute \
        bioconductor-graph bioconductor-edger bioconductor-rgraphviz \
        bioconductor-rhdf5

# ---------------------------------------------------------------------------
# 3) CRAN-only extra into the env's own library
# ---------------------------------------------------------------------------
RUN micromamba run -n h3_final \
        Rscript -e 'install.packages("zip", repos="https://cloud.r-project.org")'

# ---------------------------------------------------------------------------
# 4) *** Kubernetes fix *** — put the env's bin first so `sh -c Rscript ...`
#    (entrypoint bypassed by k8s) resolves the conda R and finds rmarkdown.
# ---------------------------------------------------------------------------
ENV CONDA_ENV=/opt/conda/envs/h3_final
ENV PATH=${CONDA_ENV}/bin:${PATH}

# ---------------------------------------------------------------------------
# 5) Pods run as uid 1000 → env must be readable. Do NOT apt-install r-base
#    (that distro R is what "shadowed" the conda R and caused the error).
# ---------------------------------------------------------------------------
USER root
RUN chmod -R a+rX ${CONDA_ENV} \
 && apt-get update \
 && apt-get install -y --no-install-recommends gzip ca-certificates \
 && rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["micromamba", "run", "-n", "h3_final"]