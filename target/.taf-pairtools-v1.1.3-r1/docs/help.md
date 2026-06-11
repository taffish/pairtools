taf-pairtools 1.1.3-r1

Purpose:
  pairtools 1.1.3 runtime for processing Hi-C alignments and .pairs/.pairsam
  contact files.

Usage:
  taf-pairtools --help
  taf-pairtools --version
  taf-pairtools -- --help
  taf-pairtools -- --version
  taf-pairtools pairtools parse -c chrom.sizes --drop-sam -o sample.pairs.gz sample.bam
  taf-pairtools pairtools sort sample.pairs.gz -o sample.sorted.pairs.gz
  taf-pairtools pairtools dedup --mark-dups --output sample.dedup.pairs.gz sample.sorted.pairs.gz
  taf-pairtools pairtools stats --yaml sample.dedup.pairs.gz

Wrapper options:
  -h, --help       Show this TAFFISH help.
  -v, --version    Show the TAFFISH package version.
  --compile        Print generated shell code instead of running it.
  --               Pass following option-leading arguments to the default
                   upstream command, pairtools.

Default command:
  pairtools

Main pairtools subcommands:
  parse, parse2, sort, merge, flip, dedup, markasdup, filterbycov, select,
  sample, split, stats, scaling, restrict, phase, header

Packaged runtime:
  Python 3.12 with pairtools 1.1.3, NumPy, SciPy, pandas, pysam, PyYAML,
  Click, Cython, bioframe, and their required Python dependencies.

Packaged external utilities:
  samtools, bgzip, gzip, lz4c, Unix sort, bash, grep, sed.

Command mode:
  This app keeps TAFFISH command mode enabled. Non-option-leading arguments run
  commands inside the same container.

  Examples:
    taf-pairtools pairtools parse --help
    taf-pairtools samtools view -h sample.bam
    taf-pairtools bgzip --help
    taf-pairtools python -c '"import pairtools; print(pairtools.__version__)"'

  For pairtools subcommands, prefer taf-pairtools pairtools <subcommand> ...
  Do not write taf-pairtools parse ... unless there is a standalone executable
  named parse in the container. Use -- for option-leading arguments to the
  default pairtools command.

Inputs:
  .sam/.bam       mapped Hi-C alignments for parse and parse2.
  chrom.sizes     two-column chromosome sizes table used by parse.
  .pairs/.pairsam tab-separated 4DN-compatible pair files.
  .gz/.lz4        compressed pair files; pairtools uses bgzip/gzip/lz4c.

Outputs:
  Outputs depend on the subcommand and include .pairs, .pairsam, .sam, .bam,
  duplicate files, stats text or YAML, scaling summaries, and filtered pair
  files. Paths ending in .gz or .lz4 are compressed automatically by pairtools'
  normal I/O layer.

Common workflows:
  Parse BAM to pairs:
    taf-pairtools pairtools parse -c chrom.sizes --drop-sam -o sample.pairs.gz sample.bam

  Sort pairs:
    taf-pairtools pairtools sort sample.pairs.gz -o sample.sorted.pairs.gz

  Mark duplicates:
    taf-pairtools pairtools dedup --mark-dups --output sample.dedup.pairs.gz sample.sorted.pairs.gz

  Select uniquely mapped pairs:
    taf-pairtools pairtools select "pair_type == 'UU'" sample.sorted.pairs.gz -o UU.pairs.gz

  Generate stats:
    taf-pairtools pairtools stats --yaml sample.dedup.pairs.gz > sample.stats.yaml

Boundaries:
  r1 is an offline pairtools runtime. It does not include read mappers such as
  BWA/BWA-MEM2, reference genomes, restriction-enzyme databases, workflow
  managers, cooler/matrix generation pipelines, Juicer Tools, or visualization
  software.

  pairtools 1.1.3 is built from the GitHub v1.1.3 source tag because the PyPI
  project is older at the time of packaging. The smoke path uses tiny packaged
  upstream fixtures; it validates command availability and minimal I/O paths,
  not a full production Hi-C workflow.

  Upstream pairtools can use pbgzip when that optional executable is installed.
  This image uses pairtools' bgzip/gzip fallback path for .gz files.

Platform:
  Native linux/amd64 and linux/arm64 builds are intended. No GPU, device,
  service, or network runtime arguments are configured.

Upstream:
  project: pairtools
  docs:    https://pairtools.readthedocs.io/
  source:  https://github.com/open2c/pairtools
  version: v1.1.3
  license: MIT
  citation: Open2C et al. Pairtools: from sequencing data to chromosome
            contacts. bioRxiv (2023). doi: 10.1101/2023.02.13.528389.
