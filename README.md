# lab-ceph

Deploy and operate a Ceph cluster from scratch.
The lab needs one bare-metal server with virtualization enabled.

Lab description: [infraguide.org/learn/ceph](https://infraguide.org/learn/ceph/)

## Repository layout
| Path | Content |
|---|---|
| `conf/` | `meta.yaml` - the labs this one builds on, `env/` - network and host layout of the environment, `render/` - what the network diagrams show, `tmuxp/` - tmux session with a window per host group; merged with the ones of the dependencies, see [conf/](https://github.com/infraguide-org/setup-sandbox/tree/main/conf) of setup-sandbox. The cloud-init of the bare-metal host is `conf/user-data.yaml` of setup-sandbox, the same for every lab |
| `deploy/cephadm/` | cephadm configuration of the Ceph cluster |
| `modules/` | additional modules, none yet |
| `slides/` | slide sources (`src`) and the script that builds the index page and `index.json` (`scripts`) |
| `status/` | `build.yml` - result of the automatic lab build, shown on the lab page |

## Environment
Rendered from `conf/env/` (merged with the ones of the dependencies) and `conf/render/net-diagram.yaml` by the slides workflow:

![Ceph environment](https://infraguide-org.github.io/lab-ceph/assets/ceph/env.svg)

The scripts that draw the diagrams are in [setup-sandbox](https://github.com/infraguide-org/setup-sandbox) (`scripts/draw`).
To render the diagrams locally (needs python3 with PyYAML), with the configs merged first:

```bash
/infraguide/setup-sandbox/scripts/merge-lab-conf . /tmp/lab
/infraguide/setup-sandbox/scripts/draw/net-diagrams.sh /tmp/lab/env.yaml /tmp/lab/conf/render/net-diagram.yaml slides/src/assets/ceph
```

## Slides
The slides are published on GitHub Pages: [infraguide-org.github.io/lab-ceph](https://infraguide-org.github.io/lab-ceph/)

| Deck | Content | Files |
|---|---|---|
| Deploy | Deploy and operate a Ceph cluster from scratch | `slides-deploy` |

Every deck is available as HTML, PDF and PPTX, for example
`https://infraguide-org.github.io/lab-ceph/slides-deploy.pdf`.
[`index.json`](https://infraguide-org.github.io/lab-ceph/index.json) lists the decks in their order, all files, the hosts of the environment (`hosts`), the path of the environment diagram (`diagram`) and the diagrams per network (`focus_diagrams`: `id`, `label`, `path`) in a machine-readable form.
The slides are also part of [infraguide.org](https://infraguide.org/learn/ceph/).

## Lab page
The page at [infraguide-org.github.io/lab-ceph](https://infraguide-org.github.io/lab-ceph/) and the lab page on
[infraguide.org](https://infraguide.org/learn/ceph/) are generated from files in this repository.
`slides/scripts/make-index.sh` writes the page and `index.json`, the infraguide.org build reads `index.json`.

| Section | Source | Content |
|---|---|---|
| Slides | `slides/src/*.md` | The decks, ordered by the `order` field in their front matter |
| Environment | `conf/env/` (merged), `conf/render/net-diagram.yaml` | Network diagram `assets/ceph/env.svg`, listed as `diagram` in `index.json`, and one diagram per network in focus mode (`env-<id>.svg`), listed as `focus_diagrams` |
| Hosts | `conf/env/` (`server_conf`, merged) | Infrastructure and lab hosts with vCPU, RAM, disks and air-gap setting, listed as `hosts` in `index.json` |
| Build | `status/build.yml` | Result of the automatic lab build |

Hosts directly in the base domain (`<host>.lab.nfgd.net`) are infrastructure, hosts in a sub-domain
(`<host>.<sub>.lab.nfgd.net`) are the lab environment. infraguide.org adds up the vCPUs, RAM and disks
of all hosts and shows the sum as the resources the lab needs.

### status/build.yml
Written by the build job on `main`, a push to `status/` republishes the page.

```yaml
date: 2026-10-05
node: node61
duration: 4306 sec
checks:
  - name: nodes_created
    text: Nodes created        # shown as is
    status: passed             # passed, failed or any other value for pending
```

The colors are derived from `status`, the file has no `color` field.

## How to create slides
The sources are Markdown files in `slides/src`, rendered with [Marp](https://marp.app/):

```bash
cd slides/src
marp          # html
marp --pdf    # pdf
marp --pptx   # pptx
```

The output goes to `slides/dist`. Every push to `main` that changes `slides/src`, `slides/scripts`, `conf/`
or `status/` builds the slides and the index page and publishes them with the workflow `.github/workflows/slides.yml`.
The order of the decks is set by the `order` field in the front matter of each deck.
