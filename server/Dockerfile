# Based on the OpenSim Linux CI pipeline from:
# https://github.com/opensim-org/opensim-core/blob/be1c0548faacf3c9b1d911cd88e6e6ce864577f9/.github/workflows/continuous_integration.yml
FROM quay.io/pypa/manylinux_2_28_x86_64

# OpenSim (Oct 5, 2026 master branch)
ARG OSIM_COMMIT="2aaa04b33463076edb06625693ad9bf98cf3bea4"
ARG OSIM_PRESET=wheels-make-linux-release
# Install packages
# About package caching:
# https://protsenko.dev/infrastructure-security/purge-dnf-package-cache/
RUN dnf install -y \
    # Packages start
    gcc-toolset-14 \
    gcc-toolset-14-gcc \
    gcc-toolset-14-gcc-c++ \
    gcc-toolset-14-gcc-gfortran \
    libtool \
    autoconf \
    pkgconfig \
    openblas-devel \
    lapack-devel \
    freeglut-devel \
    libXi-devel \
    libXmu-devel \
    doxygen \
    patchelf \
    zip \
    wget \
    pcre2-devel \
    git \
    python3-devel \
    # Packages end
    && \
    dnf clean all && \
    rm -rf /var/cache/dnf

# Setup uv
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/
# Keeps Python from buffering stdout and stderr to avoid situations where
# the application crashes without emitting any logs due to buffering.
ENV PYTHONUNBUFFERED=1

# Copy from the cache instead of linking since it's a mounted volume
ENV UV_LINK_MODE=copy

# Ensure installed tools can be executed out of the box
ENV UV_TOOL_BIN_DIR=/usr/local/bin

# Put the virtual environment OUTSIDE the mounted source tree
ENV UV_PROJECT_ENVIRONMENT=/opt/venv
ENV UV_PYTHON_INSTALL_DIR=/opt/uv/python
ENV UV_PYTHON_CACHE_DIR=/opt/uv/cache
ENV PATH="/opt/venv/bin:/bin:/usr/bin:$PATH"

# Setup Python
RUN uv venv --python 3.11 /opt/venv

# This version of numpy is required for AddBiomechanics
RUN uv pip install build numpy==1.24.4

RUN python --version
RUN python -c "import numpy; print(numpy.__version__); print(numpy.get_include())"

# Download OpenSim source (Oct 5, 2026 master branch)
RUN mkdir /opensim \
    && curl -SL https://github.com/opensim-org/opensim-core/archive/${OSIM_COMMIT}.tar.gz \
    | tar xzf - -C /opensim --strip-components=1

WORKDIR /opensim
RUN ls .
# Build dependencies
RUN cd dependencies \
 && cmake . --preset ${OSIM_PRESET} -LAH \
 && cmake --build --preset ${OSIM_PRESET} \
      --parallel
# Configure and build opensim-core
RUN cmake . \
  -DCMAKE_INSTALL_PREFIX=/opensim-core \
  -DPython3_EXECUTABLE=$(which python) \
  --preset ${OSIM_PRESET} -LAH \
  && cmake --build \
    --preset ${OSIM_PRESET} \
    --parallel

# Install opensim-core
RUN cmake --build --preset ${OSIM_PRESET} --target install
RUN (cd /opensim-core/sdk/Python && python -m build --wheel)

# Install the generated wheel in the environment
RUN uv pip install "$(find /opensim-core/sdk/Python/dist -maxdepth 1 -name '*.whl' -print -quit)"

# Install engine dependencies first (better caching)
COPY ./engine/requirements.txt /app/engine/requirements.txt
RUN uv pip install -r /app/engine/requirements.txt 

# Copy in the rest of the engine
COPY ./ /app

WORKDIR /app/engine
RUN uv pip install -e .

# Update PATH for opensim
ENV LD_LIBRARY_PATH="/opensim/dependencies/install/ezc3d/lib64:/opensim-core/sdk/lib"
ENV PATH="/opensim-core/bin:${PATH}"

# Fix venv permissions for regular users
RUN chmod -R a+rwx /opt/venv

CMD ["/bin/bash"]