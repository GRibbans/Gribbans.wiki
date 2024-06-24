[[/images/ghwiki-header-img2.jpg|Generative AI Page header of glitched geometric lines]]

Lists of software worth investigating for use in future projects.

_Tables used to simulate multiple columns. Read columns as pairs (link + desc note)_

## PAAS

_List of self hosted, OSS platform-as-a-source (PAAS)._

| SYSTEM NAME                      | DESCRIPTION                          |
| :------------------------------- | :----------------------------------- |
| [Coolify](https://coolify.io)    | Personal hosting platform            |
| [Dokploy](https://dokploy.com)   | Uses Docker and Traefik              |
| [Caprover](https://caprover.com) | Web GUI, NGINX, LetsEncrypt SSL cert |

## SAAS Cloud and Locally Hosted Platforms

_Table entries are open source and free, unless indicated._

| SYSTEM NAME                           | HOST         | DESCRIPTION                 |
| ------------------------------------- | LOCAL/CLOUD  | --------------------------- |
| ------------------------------------- | ------------ | --------------------------- |
| [Kestra](https://kestra.io)           | Local/Cloud  | Automation (data/workflow)  |
| [Windmill](https://windmill.dev)      | Local/Cloud  | Dev and task automation (OSS) |
| [Noodl](https://noodl.net)            | Local        | Local AI assisted app dev   |
| [Rundeck](https://rundeck.com)        | Local        | Task & workflow automation  |
| [n8n](https://n8n.io)                 | Local        | AI-enabled workflow automation platform (OSS) |
| [AppSmith](https://appsmith.com)      | Local        | App-dev for internal tools  |
| [Plasmic](https://www.plasmic.app/)   | Local/Cloud  | React focused B2C app dev   |
| [Flutterflow](https://flutterflow.io) | Cloud        | Developer platform for cross platform B2C apps |
| [Appwrite](https://appwrite.io)       | Cloud        | Dev platform                |
| [Supabase](https://supabase.com)      | Cloud        | Database, local host        |
| [Bildr](https://www.bildr.com)        | Cloud        | Dev platform                |
| [Bubble](https://bubble.io)           | Cloud        | B2C web app developer platform |
| [Tooljet](https://tooljet.com)        | Cloud        | Internal developer platform |
| [Retool](https://retool.com)          | Cloud        | Internal developer platform |

## CI/CD, SVC and DevOps Tooling

| SYSTEM NAME                                               | DESCRIPTION                                         |
| :---------------------------------------------------------| :-------------------------------------------------- |
| [CircleCI](https://circleci.com)                          | Circle CI                                           |
| [Argo CD](https://github.com/argoproj/argo-cd)            | Argo CD                                             |
| [Gitness](https://gitness.com)                            | OSS self-hostable SVC, CI/CD                        |
| [Gogs](https://gogs.io)                                   | Gogs                                                |
| * [Soft Serve](https://github.com/charmbracelet/soft-serve) | Local Git with SSH server                           |
| [TeamCity](https://www.jetbrains.com/teamcity)            | JetBrains mini GitHub, can be Docker hosted locally |

## I.T. Infrastructure & Environments as a Service (EAAS)

_Table entries unless indicated, are free, OSS, and self-hosted._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| * [VirtualBox](https://virtualbox.org) | Run Virtual Machines |
| [Rancher](https://rancherdesktop.io) | Container runner, manager |
| * [Docker](https://docker.io) | - |
| * [Podman](https://podman.io) | Run Kubernetes pods, Docker/Kuber containers |
| [Portainer](https://www.portainer.io) | Container manager |
| [Kind](https://kind.sigs.k8s.io) | Host Kubernetes Docker |
| [Guacamole](https://guacamole.apache.org) | Browser remote access your desktop PC |
| [Codes and Box](https://codesandbox.io)| - |
| * [DevPod](https://devpod.sh) | - |
| * [TestContainers](https://testcontainers.com) | Spin up and test specific apps/envs |
| [JetBrains Spaces](https://www.jetbrains.com/space/) | Manage remote development VMs |
| [GitHub Codespaces](https://github.com/codespaces) | Cloud development platform with AI |
| [Garden](https://garden.io) | Ephemeral Kubernetes environments for dev and |
| * [Replit](https://replit.com) | Cloud development platform with AI |
| [Kasm](https://kasmweb.com) | Access remote desktops via browser |
| [Containers.dev](https://containers.dev) | Repo for develoer containers |

## Operating Systems

_Table entries unless indicated, are free, OSS, and self-hosted._

| SYSTEM NAME | DESCRIPTION |
| ----------- | ----------- |
| [Fedora Atomic, Sway](https://fedoraproject.org/atomic-desktops/sway) | Immutable atomic OS |
| * [Alpine Linux](https://alpinelinux.org) | Tiny container OS |
| * [Alpine at Docker Hub](https://hub.docker.com/_/alpine) | Sub 5MB container image |
| [Proxmox](https://www.proxmox.com/en) | Support for running VM and Containers  |
| [TrueNAS Scale](https://www.truenas.com/truenas-scale) | Host OS, support for running VM and Containers |
| * [Windows 10 LTSC](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-10-enterprise) | Long-Term Servicing Channel barebones ver., support ends Jan 2027 |
| [Micro OS](https://microos.opensuse.org) | By openSUSE, atomic, 1GB RAM, designed for containers |

---

## To-do Task List

- [ ] HomeLab OS: ~~Proxmox~~, UnRaid, ~~OpenMediaServer~~, ~~True NAS Scale~~
- [ ] HomeLab dashboard: [Dashy](https://dashy.to/), [Heimdall](https://heimdall.site/), [Homearr](https://homarr.dev/), for bare-metal servers [Webmin](https://webmin.com/)
- [ ] HomeLab security: TailScale, LetsEncrypt etc.
- [ ] Tigerbeetle - what should the section title be?
- [ ] Rebase the page. Sharpen up entries and provide clear use case for each table.
- [ ] Add entry for MiniKube, K3D, K3S, K0S, ~~and Garden.io~~
- [ ] Add IDE cursor.sh (built in AI assistant)
- [ ] Add table on terminals, CLI: terminal-xm, aider, nushell.sh, micro, LazyGIT

### Completed To-do

- [x] ~~Create table for CDE's~~
- [x] ~~Add DevContainers / TestContainer desktop~~
- [x] ~~Add Kestra, n8n, Windmill~~
- [x] ~~Add ToolJet, Retool~~
- [x] ~~Add Guacamole / Kasm for Remote access~~
