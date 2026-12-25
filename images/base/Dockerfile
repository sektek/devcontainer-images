ARG VARIANT=resolute
ARG NODE_VERSION=26
ARG PYTHON_VERSION=3
ARG TOFU_VERSION=1.13-minimal

FROM node:${NODE_VERSION} AS node-stage
FROM python:${PYTHON_VERSION} AS python-stage
FROM astral/uv:latest AS uv
FROM grafana/logcli:latest AS logcli
FROM grafana/mimirtool:latest AS mimirtool
FROM grafana/tempo-cli:latest AS tempo-cli
FROM amazon/aws-cli AS aws-cli
FROM hashicorp/vault:latest AS vault-cli
FROM duckdb/duckdb:latest AS duckdb-cli
FROM ngrok/ngrok:latest AS ngrok
FROM ghcr.io/opentofu/opentofu:${TOFU_VERSION} AS tofu

FROM buildpack-deps:${VARIANT}

COPY --from=logcli /usr/bin/logcli /usr/bin/logcli
COPY --from=mimirtool /bin/mimirtool /usr/bin/mimirtool
COPY --from=tempo-cli /tempo-cli /usr/bin/tempo-cli

COPY --from=node-stage /usr/local /usr/local
COPY --from=node-stage /opt /opt

COPY --from=aws-cli /usr/local /usr/local
COPY --from=vault-cli /bin/vault /usr/local/bin/vault
COPY --from=duckdb-cli /duckdb /usr/local/bin/duckdb
COPY --from=ngrok /bin/ngrok /usr/local/bin/ngrok

COPY --from=python-stage /usr/local /usr/local
COPY --from=uv /uv /uvx /usr/local/bin/

COPY --from=tofu /usr/local/bin/tofu /usr/bin/tofu

ARG VARIANT
ARG USERNAME=dev
ARG NPM_GLOBAL=/usr/local/share/npm-global

RUN mkdir -p -m 755 /etc/apt/keyrings \
    && out=$(mktemp) && wget -nv -O$out https://cli.github.com/packages/githubcli-archive-keyring.gpg \
    && cat $out | tee /etc/apt/keyrings/githubcli-archive-keyring.gpg > /dev/null \
    && chmod go+r /etc/apt/keyrings/githubcli-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | tee /etc/apt/sources.list.d/github-cli.list > /dev/null \
    && sed -i '/path-exclude=\/usr\/share\/man/s/^/#/' /etc/dpkg/dpkg.cfg.d/excludes \
    && apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends \
    apt-transport-https \
    bash-completion \
    ca-certificates \
    cmake \
    dialog \
    direnv \
    dirmngr \
    dnsutils \
    erofs-utils \
    eza \
    gawk \
    gnupg2 \
    gh \
    htop \
    iptables \
    iproute2 \
    iputils-ping \
    jq \
    less \
    libbluetooth-dev \
    libstdc++-11-dev \
    lsof \
    locales \
    man-db \
    manpages \
    manpages-dev \
    manpages-posix \
    manpages-posix-dev \
    netcat-openbsd \
    pigz \
    postgresql-client \
    psmisc \
    redis-tools \
    ripgrep \
    socat \
    sqlite3 \
    strace \
    sudo \
    telnet \
    tk-dev \
    tmux \
    unminimize \
    uuid-dev \
    uuid-runtime \
    vim-tiny \
    zsh \
    ; \
    apt-get -y install --reinstall git-man \
    ; \
    mv /usr/bin/man.REAL /usr/bin/man \
    ; \
    echo "en_US.UTF-8 UTF-8" > /etc/locale.gen \
    && locale-gen \
    ; \
    mandb -c \
    ; \
    apt-get -y upgrade --no-install-recommends \
    ; \
    apt-get purge -y imagemagick \
    imagemagick-6-common \
    libmagickcore-7.q16-dev  \
    libmagickcore-dev \
    libmagickwand-7.q16-dev \
    libmagickwand-dev \
    ; \
    out=$(mktemp) && wget -nv -O$out https://download.docker.com/linux/ubuntu/gpg \
    && cat $out | tee /etc/apt/keyrings/docker-archive-keyring.asc > /dev/null \
    && chmod go+r /etc/apt/keyrings/docker-archive-keyring.asc \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker-archive-keyring.asc] https://download.docker.com/linux/ubuntu ${VARIANT} stable main" | tee /etc/apt/sources.list.d/docker.list > /dev/null \
    && apt-get update \
    && apt-get -y install --no-install-recommends \
    docker-buildx-plugin \
    docker-ce \
    docker-ce-cli \
    docker-compose-plugin \
    ; \
    apt-get autoremove -y \
    ; \
    rm -rf /var/lib/apt/lists/* \
    ; \
    setcap -r /usr/local/bin/vault || true

ARG BAT_VERSION=0.27.0
ARG FNM_VERSION=1.39.0
ARG GCX_VERSION=1.11.0
ARG FNM_ARCH
ARG TARGETARCH

RUN FNM_ARCH=$([ "$TARGETARCH" = "arm64" ] && echo "arm64" || echo "linux") && echo "Target architecture: $TARGETARCH, FNM architecture: $FNM_ARCH" \
    && wget https://github.com/sharkdp/bat/releases/download/v${BAT_VERSION}/bat_${BAT_VERSION}_${TARGETARCH}.deb \
    && dpkg -i bat_${BAT_VERSION}_${TARGETARCH}.deb \
    && rm bat_${BAT_VERSION}_${TARGETARCH}.deb \
    && wget https://github.com/Schniz/fnm/releases/download/v${FNM_VERSION}/fnm-${FNM_ARCH}.zip \
    && unzip fnm-${FNM_ARCH}.zip -d /usr/local/bin/ \
    && rm fnm-${FNM_ARCH}.zip \
    && wget https://github.com/grafana/gcx/releases/download/v${GCX_VERSION}/gcx_${GCX_VERSION}_linux_${TARGETARCH}.tar.gz \
    && tar -xzf gcx_${GCX_VERSION}_linux_${TARGETARCH}.tar.gz -C /usr/local/bin/ gcx \
    && rm gcx_${GCX_VERSION}_linux_${TARGETARCH}.tar.gz \
    && npm install -g @anthropic-ai/claude-code --allow-scripts=@anthropic-ai/claude-code \
    && npm install -g @github/copilot \
    && npm install -g @openai/codex \
    && curl -fsSL https://fnm.vercel.app/install | bash -s -- --skip-shell --install-dir /usr/local/bin

ARG USERNAME=dev
ARG NPM_GLOBAL=/usr/local/share/npm-global

RUN if cat /etc/passwd | grep -e "^ubuntu:" > /dev/null 2>&1; then userdel -f ubuntu; fi \
    && if cat /etc/group | grep -e "^ubuntu:" > /dev/null 2>&1; then groupdel ubuntu; fi \
    && if ! cat /etc/group | grep -e "^npm:" > /dev/null 2>&1; then groupadd -r npm; fi \
    && if ! cat /etc/passwd | grep -e "^${USERNAME}:" > /dev/null 2>&1; then useradd -m ${USERNAME}; fi \
    && chsh -s /bin/zsh ${USERNAME} \
    && usermod -a -G npm ${USERNAME} \
    && umask 0002 \
    && mkdir -p ${NPM_GLOBAL} \
    && touch /usr/local/etc/npmrc \
    && chown ${USERNAME}:npm ${NPM_GLOBAL} /usr/local/etc/npmrc \
    && chmod g+s ${NPM_GLOBAL} \
    && npm install -g npm@latest \
    && npm config -g set prefix ${NPM_GLOBAL} \
    && su ${USERNAME} -c "npm config -g set prefix ${NPM_GLOBAL}" \
    && npm install -g @sektek/gen @sektek/generator-base @sektek/generator-js \
    && ln -s ${NPM_GLOBAL}/bin/gen /usr/local/bin/gen \
    && npm cache clean --force > /dev/null 2>&1 \
    && echo ${USERNAME} ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME \
    && chmod 0440 /etc/sudoers.d/$USERNAME

USER ${USERNAME}
