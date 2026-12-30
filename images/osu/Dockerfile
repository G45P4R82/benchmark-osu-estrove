# OSU Micro-Benchmarks sobre MPICH TCP, com sshd para bootstrap MPI
# em cluster k3s sem MPI Operator.
#
# Build:
#   docker build -t <repo>/osu-bench:<tag> images/osu/
#
# Pin de versoes via ARG; mudar para bater com a Fase 3 do plano.

FROM debian:12-slim AS build

ARG MPICH_VERSION=4.2.3
ARG OSU_VERSION=7.4

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      curl \
      file \
      gfortran \
      python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /src

# MPICH com device ch4:ofi (default moderno); TCP via libfabric sockets.
RUN curl -fsSL "https://www.mpich.org/static/downloads/${MPICH_VERSION}/mpich-${MPICH_VERSION}.tar.gz" \
      -o mpich.tar.gz \
    && tar xf mpich.tar.gz \
    && cd "mpich-${MPICH_VERSION}" \
    && ./configure \
         --prefix=/opt/mpich \
         --with-device=ch4:ofi \
         --disable-fortran \
    && make -j"$(nproc)" \
    && make install \
    && cd .. && rm -rf "mpich-${MPICH_VERSION}" mpich.tar.gz

ENV PATH=/opt/mpich/bin:$PATH

# OSU Micro-Benchmarks contra o MPICH acima.
RUN curl -fsSL "https://mvapich.cse.ohio-state.edu/download/mvapich/osu-micro-benchmarks-${OSU_VERSION}.tar.gz" \
      -o osu.tar.gz \
    && tar xf osu.tar.gz \
    && cd "osu-micro-benchmarks-${OSU_VERSION}" \
    && ./configure \
         --prefix=/opt/osu \
         CC=/opt/mpich/bin/mpicc \
         CXX=/opt/mpich/bin/mpicxx \
    && make -j"$(nproc)" \
    && make install \
    && cd .. && rm -rf "osu-micro-benchmarks-${OSU_VERSION}" osu.tar.gz


FROM debian:12-slim

RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      ca-certificates \
      iproute2 \
      iputils-ping \
      libgomp1 \
      openssh-client \
      openssh-server \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /opt/mpich /opt/mpich
COPY --from=build /opt/osu /opt/osu

ENV PATH=/opt/mpich/bin:/opt/osu/libexec/osu-micro-benchmarks/mpi/pt2pt:$PATH
ENV LD_LIBRARY_PATH=/opt/mpich/lib

# sshd minimo para bootstrap Hydra-via-SSH; chaves vem por Secret montado
# em /root/.ssh no runtime (ver k8s/osu-hostnet.yaml).
RUN mkdir -p /var/run/sshd /root/.ssh \
    && sed -ri \
         -e 's/^#?PermitRootLogin.*/PermitRootLogin prohibit-password/' \
         -e 's/^#?PasswordAuthentication.*/PasswordAuthentication no/' \
         -e 's/^#?UsePAM.*/UsePAM no/' \
         /etc/ssh/sshd_config \
    && printf 'Host *\n  StrictHostKeyChecking no\n  UserKnownHostsFile /dev/null\n  LogLevel ERROR\n' \
         > /root/.ssh/config \
    && ssh-keygen -A

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D", "-e"]
