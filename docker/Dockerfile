FROM rust:1.98.0-trixie

ARG USER_UID
ARG USER_GID
ENV EMSDK_VERSION=6.0.7
ENV PNPM_VERSION=10.18.2

# Install emscripten (node is installed together)
RUN rustup target add wasm32-unknown-emscripten

RUN git clone --branch ${EMSDK_VERSION} https://github.com/emscripten-core/emsdk.git /usr/local/emsdk \
    && cd /usr/local/emsdk \
    && ./emsdk install ${EMSDK_VERSION} \
    && ./emsdk activate ${EMSDK_VERSION}

RUN bash -c "source /usr/local/emsdk/emsdk_env.sh && npm install -g pnpm@${PNPM_VERSION}"

RUN groupadd --gid ${USER_GID} agent \
    && useradd --uid ${USER_UID} --gid ${USER_GID} -m -s /bin/bash agent
USER agent
WORKDIR /home/agent

RUN echo "EMSDK_QUIET=1 source /usr/local/emsdk/emsdk_env.sh" >> /home/agent/.bashrc

# pnpm
ENV PNPM_HOME=/home/agent/.local/share/pnpm
ENV PATH=$PNPM_HOME:$PATH

RUN mkdir -p $PNPM_HOME
RUN echo "export PNPM_HOME=$PNPM_HOME" >> /home/agent/.bashrc
RUN echo "export PATH=\$PNPM_HOME:\$PATH" >> /home/agent/.bashrc

RUN bash -c "source /usr/local/emsdk/emsdk_env.sh && pnpm config set --location global minimumReleaseAge 10080 && pnpm install -g @openai/codex>=0.153.0"
RUN mkdir -p /home/agent/.codex

# rustfmt
RUN rustup component add rustfmt

ENV CARGO_HOME=/home/agent/.cargo
RUN mkdir -p $CARGO_HOME
