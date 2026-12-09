FROM mambaorg/micromamba:2.0.3

COPY ./environment/env_final_pyr.yml .

RUN micromamba env create -f env_final_pyr.yml && micromamba clean --all --yes



RUN micromamba run -n h3_final micromamba clean --all -y


SHELL ["micromamba", "run", "-n", "h3_final", "/bin/bash", "-c"]
RUN Rscript -e 'install.packages( pkgs = "zip", repos = "https://cloud.r-project.org")'
RUN Rscript  -e 'BiocManager::install("ComplexHeatmap")'
RUN Rscript  -e 'BiocManager::install("Biobase")'

# ENTRYPOINT ["micromamba", "run", "-n", "h3_final"]

# RUN micromamba run -n h3_final micromamba clean --all -y

ENV CONDA_ENV=/opt/conda/envs/h3_final
ENV PATH=${CONDA_ENV}/bin:${PATH}
# USER root
# RUN apt-get update && apt-get install -y --fix-missing r-base 
# RUN apt-get update && apt-get upgrade -y && apt-get install -y gzip
# RUN apt-get autoremove


USER root
RUN chmod -R a+rX ${CONDA_ENV} \
 && apt-get update \
 && apt-get install -y --no-install-recommends gzip ca-certificates \
 && rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["micromamba", "run", "-n", "h3_final"]

