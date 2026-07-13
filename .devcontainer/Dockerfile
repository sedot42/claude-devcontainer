FROM condaforge/miniforge3:latest

# The "claude-code-config" named volume is mounted onto /home/ubuntu/.claude at
# container start (see mounts in devcontainer.json). Docker only initializes a
# *fresh, empty* named volume by copying in the ownership/content that already
# exists at the mount path in the image, so this directory must exist and be
# owned by "ubuntu" here, before the volume is ever mounted. Without this, the
# volume is created root-owned and, since sudo is intentionally unavailable
# below, the ubuntu user can never write its Claude Code credentials there and
# login never persists.
RUN mkdir -p /home/ubuntu/.claude \
    && chown -R ubuntu:ubuntu /home/ubuntu/.claude

# [Optional] Uncomment this section to install additional OS packages.
# This must run before "USER ubuntu" below, since there is no sudo available
# afterwards (intentionally, to keep the non-root user from escalating).
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends ripgrep fzf curl ca-certificates tree htop

# Runtime libraries + fonts for headless Chromium (used by playwright for
# browser testing and by kaleido/choreographer for plotly static image
# export). The browser binaries themselves are downloaded as "ubuntu" further
# below; `npx playwright install --with-deps` can't do all of this in one go
# here because node only becomes available through the devcontainer feature
# AFTER this image is built, and the apt part needs the root user, which is
# unavailable after the "USER ubuntu" switch.
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
       libglib2.0-0t64 libnss3 libnspr4 libatk1.0-0t64 libatk-bridge2.0-0t64 \
       libatspi2.0-0t64 libcups2t64 libdbus-1-3 libasound2t64 libcairo2 \
       libpango-1.0-0 libgbm1 libxkbcommon0 libx11-6 libx11-xcb1 libxcb1 \
       libxcomposite1 libxdamage1 libxext6 libxfixes3 libxrandr2 \
       fonts-liberation fonts-dejavu-core

# The Miniforge image installs conda at /opt/conda owned by root. Since sudo is
# intentionally unavailable after the "USER ubuntu" switch below, hand ownership
# of the conda tree to "ubuntu" here so the non-root user can install packages
# into the base environment (and create new envs) at runtime without escalation.
RUN chown -R ubuntu:ubuntu /opt/conda

USER ubuntu

# Copy environment.yml (if found) to a temp location so we update the environment. Also
# copy "noop.txt" so the COPY instruction does not fail if no environment.yml exists.
RUN conda init
COPY --chown=ubuntu:ubuntu environment.yml* /tmp/conda-tmp/
RUN if [ -f "/tmp/conda-tmp/environment.yml" ]; then umask 0002 && conda env update -n base -f /tmp/conda-tmp/environment.yml; fi \
    && rm -rf /tmp/conda-tmp

# Download the headless browsers (their apt runtime libraries are installed
# above): playwright's chromium for browser testing, plus Chrome for
# plotly/kaleido static image export (fig.write_image).
RUN playwright install chromium && plotly_get_chrome -y

ENV PATH="/home/ubuntu/.local/bin:${PATH}"
RUN curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
RUN rtk init -g --auto-patch
ENV HOME=/home/ubuntu

# [Optional] Uncomment to install a different version of Python than the default
# RUN conda install -y python=3.6 \
#     && pip install --no-cache-dir pipx \
#     && pipx reinstall-all
