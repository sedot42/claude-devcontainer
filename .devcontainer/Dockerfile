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
    && apt-get -y install --no-install-recommends ripgrep fzf curl ca-certificates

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

ENV PATH="/home/ubuntu/.local/bin:${PATH}"
RUN curl -fsSL https://raw.githubusercontent.com/rtk-ai/rtk/refs/heads/master/install.sh | sh
RUN rtk init -g
ENV HOME=/home/ubuntu

# [Optional] Uncomment to install a different version of Python than the default
# RUN conda install -y python=3.6 \
#     && pip install --no-cache-dir pipx \
#     && pipx reinstall-all
