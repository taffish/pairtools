# pairtools

TAFFISH wrapper for [pairtools](https://github.com/open2c/pairtools) 1.1.3,
the Open2C command-line toolkit for processing Hi-C sequencing alignments into
`.pairs` / `.pairsam` contact files and operating on those files.

## Package Identity

- name: `pairtools`
- command: `taf-pairtools`
- kind: `tool`
- TAFFISH version: `1.1.3-r1`
- container image: `ghcr.io/taffish/pairtools:1.1.3-r1`
- upstream: `open2c/pairtools` tag `v1.1.3`
- runtime: Python 3.12
- app license: Apache-2.0
- upstream license: MIT

## What Is Included

The image builds pairtools from the upstream GitHub `v1.1.3` source tarball.
This matters because the GitHub release is newer than the current PyPI release
line, which is still at 1.1.2.

The packaged CLI is the upstream `pairtools` command, including subcommands:

- `parse`, `parse2`
- `sort`, `merge`, `flip`
- `dedup`, `markasdup`, `filterbycov`
- `select`, `sample`
- `split`
- `stats`, `scaling`
- `restrict`, `phase`
- `header`

The Python runtime includes pairtools' declared Python dependencies such as
NumPy, SciPy, pandas, pysam, PyYAML, Click, Cython, and bioframe. The image also
includes command-line utilities used by pairtools I/O paths: Unix `sort`,
`samtools`, `bgzip`, `gzip`, `lz4c`, `bash`, `grep`, and `sed`.

Tiny upstream test fixtures are installed under
`/opt/pairtools/share/testdata` for smoke validation and debugging examples.

## Usage

Show TAFFISH package help:

```sh
taf-pairtools --help
```

Show upstream pairtools help or version:

```sh
taf-pairtools -- --help
taf-pairtools -- --version
taf-pairtools pairtools parse --help
```

Run the default upstream command:

```sh
taf-pairtools pairtools parse -c chrom.sizes --drop-sam -o sample.pairs sample.bam
```

Because TAFFISH command mode is enabled, commands inside the same container can
also be called directly:

```sh
taf-pairtools samtools view -h sample.bam
taf-pairtools bgzip --help
taf-pairtools python -c '"import pairtools; print(pairtools.__version__)"'
```

For pairtools subcommands, prefer `taf-pairtools pairtools <subcommand> ...`.
Do not write `taf-pairtools parse ...`, because `parse` is a pairtools
subcommand, not a standalone executable in the container. For pairtools options
that begin with `-`, put `--` before them so the TAFFISH wrapper passes the
option to the default `pairtools` command.

## Common Workflows

Parse alignments to `.pairs`:

```sh
taf-pairtools pairtools parse \
  -c chrom.sizes \
  --drop-sam \
  -o sample.pairs.gz \
  sample.bam
```

Sort pairs:

```sh
taf-pairtools pairtools sort sample.pairs.gz -o sample.sorted.pairs.gz
```

Remove or mark duplicates:

```sh
taf-pairtools pairtools dedup \
  --mark-dups \
  --output sample.dedup.pairs.gz \
  --output-dups sample.dups.pairs.gz \
  sample.sorted.pairs.gz
```

Generate statistics:

```sh
taf-pairtools pairtools stats --yaml sample.dedup.pairs.gz > sample.stats.yaml
```

Filter pairs:

```sh
taf-pairtools pairtools select "pair_type == 'UU'" sample.sorted.pairs.gz -o selected.pairs.gz
```

## Inputs And Outputs

Pairtools reads mapped Hi-C alignments (`.sam` / `.bam`) and tab-separated
`.pairs` / `.pairsam` files. Most subcommands can read from stdin when no input
path is given.

Pairtools writes `.pairs`, `.pairsam`, `.sam`, `.bam`, statistics, or helper
tables depending on the subcommand. Paths ending in `.gz` are compressed with
pairtools' `bgzip` / `gzip` fallback path in this image; paths ending in `.lz4`
use `lz4c`. Upstream pairtools can use `pbgzip` when it is installed, but r1
does not bundle a separate `pbgzip` executable because it is optional and not
available as a standard Debian bookworm package.

Pairtools preserves and manipulates file headers and processing history as part
of the `.pairs` / `.pairsam` format contract.

## Boundaries

r1 is an offline pairtools runtime. It does not bundle read mappers such as
BWA/BWA-MEM2, reference genomes, restriction-enzyme databases, workflow
managers, coolers, cooler balancing/reporting pipelines, Juicer Tools, or
interactive visualization software.

The image provides the core pairtools CLI and the external utilities that
pairtools itself calls for common compression, sorting, and BAM I/O paths.
Large Hi-C workflow decisions, mapping, reference preparation, and downstream
matrix generation remain outside this tool app.

The smoke tests use upstream tiny fixtures and synthetic output checks. They
validate the container, declared dependencies, command surface, compressed I/O,
BAM parsing through `samtools`, sorting, selection, stats, and deduplication;
they are not a substitute for validating a full production Hi-C workflow.

## Platform Notes

Native `linux/amd64` and `linux/arm64` builds are intended. The image builds
pairtools from source with Cython extensions and uses Python 3.12. No GPU,
device, service, or network runtime arguments are configured.

## Citation

Open2C, Abdennur N, Fudenberg G, Flyamer IM, Galitsyna AA, Goloborodko A,
Imakaev M, Venev SV. Pairtools: from sequencing data to chromosome contacts.
bioRxiv (2023). doi: `10.1101/2023.02.13.528389`.
