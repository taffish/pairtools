ARG PAIRTOOLS_VERSION=1.1.3
ARG PAIRTOOLS_SOURCE_SHA256=5d342e18538312d0592b8ab70ff380d3b27e22a5a590c943a17e4b51e543babf
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM python:3.12-slim-bookworm AS builder

ARG PAIRTOOLS_VERSION
ARG PAIRTOOLS_SOURCE_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        ca-certificates \
        curl \
        g++ \
        gcc \
        libc6-dev \
        make \
        tar \
    ; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/pairtools

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/open2c/pairtools/archive/refs/tags/v${PAIRTOOLS_VERSION}.tar.gz" \
      -o pairtools.tar.gz; \
    echo "${PAIRTOOLS_SOURCE_SHA256}  pairtools.tar.gz" | sha256sum -c -; \
    tar -xzf pairtools.tar.gz --strip-components=1; \
    python -m venv /opt/pairtools; \
    /opt/pairtools/bin/python -m pip install --no-cache-dir --upgrade pip setuptools wheel; \
    /opt/pairtools/bin/python -m pip install --no-cache-dir numpy cython pysam; \
    /opt/pairtools/bin/python -m pip install --no-cache-dir --no-build-isolation .; \
    /opt/pairtools/bin/python -m pip check; \
    mkdir -p /opt/pairtools/share/doc/pairtools /opt/pairtools/share/licenses/pairtools /opt/pairtools/share/testdata; \
    cp -a README.md CHANGES.md pyproject.toml /opt/pairtools/share/doc/pairtools/; \
    cp -a tests/data/. /opt/pairtools/share/testdata/; \
    install -m 0644 LICENSE /opt/pairtools/share/licenses/pairtools/LICENSE; \
    printf "%s\n" "${PAIRTOOLS_VERSION}" > /opt/pairtools/share/doc/pairtools/VERSION; \
    /opt/pairtools/bin/pairtools --version | grep -Fx "pairtools, version ${PAIRTOOLS_VERSION}" >/dev/null; \
    /opt/pairtools/bin/python -c "import pairtools, bioframe, click, numpy, pandas, pysam, scipy, yaml; assert pairtools.__version__ == '${PAIRTOOLS_VERSION}'"; \
    /opt/pairtools/bin/pairtools --help | grep -F "Flexible tools for Hi-C data processing" >/dev/null; \
    /opt/pairtools/bin/pairtools parse --help | grep -F "Find ligation pairs" >/dev/null; \
    /opt/pairtools/bin/pairtools sort --help | grep -F "Sort a .pairs/.pairsam file" >/dev/null

FROM python:3.12-slim-bookworm

ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    apt-get -o Acquire::Retries=5 update; \
    apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
        bash \
        ca-certificates \
        coreutils \
        gawk \
        grep \
        gzip \
        libstdc++6 \
        lz4 \
        samtools \
        sed \
        tabix \
    ; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/pairtools /opt/pairtools

ENV PATH=/opt/pairtools/bin:${PATH}
ENV PAIRTOOLS_HOME=/opt/pairtools
ENV PAIRTOOLS_TESTDATA=/opt/pairtools/share/testdata

RUN set -eux; \
    command -v pairtools >/dev/null; \
    command -v python >/dev/null; \
    command -v python3 >/dev/null; \
    command -v samtools >/dev/null; \
    command -v bgzip >/dev/null; \
    command -v lz4c >/dev/null; \
    command -v bash >/dev/null; \
    command -v sort >/dev/null; \
    pairtools --version | grep -Fx "pairtools, version 1.1.3" >/dev/null; \
    python -c "import pairtools, bioframe, click, numpy, pandas, pysam, scipy, yaml; assert pairtools.__version__ == '1.1.3'"; \
    pairtools --help | grep -F "Flexible tools for Hi-C data processing" >/dev/null; \
    pairtools parse --help | grep -F "Find ligation pairs" >/dev/null; \
    pairtools sort --help | grep -F "Sort a .pairs/.pairsam file" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-pairtools-runtime-check; \
    rm -rf "$tmp"; \
    mkdir -p "$tmp"; \
    cp /opt/pairtools/share/testdata/mock.sam "$tmp/mock.sam"; \
    cp /opt/pairtools/share/testdata/mock.chrom.sizes "$tmp/mock.chrom.sizes"; \
    samtools view -bS "$tmp/mock.sam" > "$tmp/mock.bam"; \
    pairtools parse --walks-policy mask -c "$tmp/mock.chrom.sizes" --drop-sam -o "$tmp/parsed.pairs" "$tmp/mock.bam"; \
    test -s "$tmp/parsed.pairs"; \
    grep -F "#columns: readID chrom1 pos1 chrom2 pos2 strand1 strand2 pair_type" "$tmp/parsed.pairs" >/dev/null; \
    pairtools sort /opt/pairtools/share/testdata/mock.4flip.pairs -o "$tmp/sorted.pairs.gz"; \
    test -s "$tmp/sorted.pairs.gz"; \
    bgzip -dc "$tmp/sorted.pairs.gz" > "$tmp/sorted.pairs"; \
    grep -F "#sorted: chr1-chr2-pos1-pos2" "$tmp/sorted.pairs" >/dev/null; \
    pairtools stats --yaml /opt/pairtools/share/testdata/mock.4stats.pairs > "$tmp/stats.yaml"; \
    grep -F "total: 9" "$tmp/stats.yaml" >/dev/null; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=pairtools
