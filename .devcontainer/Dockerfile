FROM postgres:17

# apt系
RUN apt update && apt install -y \
    git \
    tree \
    sudo \
    && rm -rf /var/lib/apt/lists/* \
    && echo "postgres ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/postgres
