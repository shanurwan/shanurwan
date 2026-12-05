# Hi, I'm Wan Nur Shafiqah

SRE in Malaysia (UTC+8): Kubernetes, PostgreSQL, observability, failure drills. **Open to SRE and platform roles, remote, from January 2027.**

## Recent work: Multigres on real clouds

I run [Multigres](https://multigres.com) on Amazon EKS across three zones, break it on purpose, and measure what the application sees.

- **[Interactive lab](https://shanurwan.github.io/multigres-eks-drills/)**: 11 recorded day-2 runs (a zone cut off, a full disk, rolling and node group upgrades, switchovers) replayed second by second in 3D.
- **[multigres-eks-drills](https://github.com/shanurwan/multigres-eks-drills)**: the Terraform, the drills and every result. 0 of 2.7 million acknowledged writes lost.
- **[multigres-ha-scorecard](https://github.com/shanurwan/multigres-ha-scorecard)**: the same kind of drills against each new operator `current` build on Kind: write gap, acknowledged writes lost and time to Healthy, compared with the build before.
- Issues and PRs: multigres-operator [#853](https://github.com/multigres/multigres-operator/pull/853), [#850](https://github.com/multigres/multigres-operator/issues/850), [#858](https://github.com/multigres/multigres-operator/issues/858) · multigres [#1728](https://github.com/multigres/multigres/issues/1728), [#1729](https://github.com/multigres/multigres/issues/1729), [#1734](https://github.com/multigres/multigres/issues/1734) · vitess [#22127](https://github.com/vitessio/vitess/pull/22127)

## Also

- **[cnpg-restore-check](https://github.com/shanurwan/cnpg-restore-check)**: scheduled restore checks for CloudNativePG backups, in Go.
- **[pg-pressure-lab](https://github.com/shanurwan/pg-pressure-lab)**: PostgreSQL and PgBouncer under pressure, with interactive replays of every run.
