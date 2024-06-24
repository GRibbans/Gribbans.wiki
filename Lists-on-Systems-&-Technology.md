[[/images/ghwiki-header-img2.jpg|Generative AI Page header of glitched geometric lines]]

Lists of software worth investigating for use in future projects.

_Tables used to simulate multiple columns. Read columns as pairs (link + desc note)_

## PAAS

_List of self hosted, OSS platform-as-a-source (PAAS)._

| URLs                     | My Notes                    | URLs cont.            | My Notes                             |
| :------------------------| :---------------------------| :---------------------| :------------------------------------|
| https://coolify.io/      | Personal hosting platform   | https://caprover.com/ | Web GUI, NGINX, LetsEncrypt SSL cert |
| https://dokploy.com/     | Uses Docker and Traefik     |                       |                                      |

## SAAS

### Remote Hosted Platforms

| URLs                     | My Notes              | URLs cont.                  | My Notes              |
| :------------------------| :---------------------| :---------------------------| :---------------------|
| https://www.plasmic.app/ | React focused app dev | https://flutterflow.io/     | Dev, cross platform   |
| https://appwrite.io/     | Dev platform          | https://supabase.com/       | Database, local host  |
| https://www.bildr.com/   | Dev platform          | https://bubble.io           | Create B2C apps       |
| https://replit.com/ *    | Dev platform with AI  | https://tooljet.com/        | Internal dev platform |

### Local Host Platforms

_Table entries are open source and free, unless indicated._

| URLs                 | My Notes                    | URLs cont.                        | My Notes                   |
| :--------------------| :---------------------------| :---------------------------------| :------------------------- |
| https://kestra.io/ * | Automation (data/workflow)  | https://n8n.io/                   | Workflow automation        |
| https://windmill.dev | Dev and task automation     | https://kasmweb.com/              | Access pc's via browser    |
| https://noodl.net/   | Local AI assisted app dev   | https://appsmith.com/             | App-dev for internal tools |
| https://rundeck.com/ | Task & workflow automation  | - | - |

## AI-enabled Platforms

| [n8n](https://n8n.io) | AI-enabled workflow automation platform (OSS)(F) |

## CI/CD and SVC

| URL                                          | Description | Notes                        |
| :--------------------------------------------| :-----------|:-----------------------------|
| https://circleci.com/                        | Circle CI   |                              |
| https://github.com/argoproj/argo-cd          | Argo CD     |                              |
| https://gitness.com/                         | Gitness     | OSS self-hostable SVC, CI/CD |
| https://gogs.io/                             | Gogs        |                              |
| https://github.com/charmbracelet/soft-serve  | Soft Server | Local Git with SSH server    |

## I.S. and I.T. Infrastructure (WIP)

_Table entries unless indicated, are free, OSS, and self-hosted._

| URL                                            | My Notes                  | URLs cont.                    | My Notes                 |
| :----------------------------------------------| :-------------------------| :-----------------------------| :------------------------|
| https://virtualbox.org/ *                      | Run VMs                   | https://www.portainer.io/     | Container manager        |
| https://rancherdesktop.io/                     | Container runner, manager | https://kind.sigs.k8s.io/     | Host Kubernetes Docker   |
| Add Docker         *                           | -                         | https://containers.dev/       | Repo for dev containers  |
| Add Podman *                                   | -                         | https://guacamole.apache.org/ | Browser access home PC   |
| [Fedora Atomic, Sway](https://fedoraproject.org/atomic-desktops/sway) | Immutable atomic OS | https://podman.io/ * | Container manager | 

## Environments as a Service (EAAS) (WIP)

| URL                          | Notes                             |
| :--------------------------- |:--------------------------------- |
| https://codesandbox.io/      | -                                 |
| https://devpod.sh/           | -                                 |
| https://testcontainers.com/  | -                                 |
| JetBrains Spaces             | -                                 |
| GitHub Codespaces            | -                                 |
| [Garden](https://garden.io/) | Ephemeral Kubernetes environments |

---

## To-do Task List

- [ ] HomeLab OS: Proxmox, UnRaid, OpenMediaServer, True NAS Scale
- [ ] HomeLab dashboard: [Dashy](https://dashy.to/), [Heimdall](https://heimdall.site/), [Homearr](https://homarr.dev/), for bare-metal servers [Webmin](https://webmin.com/)
- [ ] HomeLab security: TailScale, LetsEncrypt etc.
- [ ] Tigerbeetle - what should the section title be?

- [ ] Rebase the page. Sharpen up entries and provide clear use case for each table.
- [ ] Add entry for MiniKube, K3D, K3S, K0S, ~~and Garden.io~~
- [ ] Add IDE cursor.sh (built in AI assistant)
- [ ] Add terminal/CLI shells: terminal-xm, aider, nushell.sh, and micro.

### Completed To-do

- [x] ~~Create table for CDE's~~
- [x] ~~Add DevContainers / TestContainer desktop~~
- [x] ~~Add Kestra, n8n, Windmill~~
- [x] ~~Add ToolJet, Retool~~
- [x] ~~Add Guacamole / Kasm for Remote access~~
