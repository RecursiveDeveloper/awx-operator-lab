## 🚀 About Me

I'm a junior DevOps engineer with some expertise in BackEnd development using Java and Node.js; scripting skills with Python, Bash and JavaScript; besides CI/CD and cloud knowledge of AWS and Azure.

<p align="center">
<img src="https://c4.wallpaperflare.com/wallpaper/694/164/1000/digital-art-animals-eagle-bird-of-prey-birds-hd-wallpaper-preview.jpg" alt="Logo" width="400" height="230">
</p>

![linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![javascript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![nodejs](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![mysql](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=Jenkins&logoColor=white)
![aws](https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![azuredevops](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azure-devops&logoColor=white)

## 🔗 Portfolio

[![portfolio](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/RecursiveDeveloper)
[![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhoan-jesus-ortiz-sandoval-a66152198/)

# AWX Operator Lab

This project provides a local lab for learning **AWX**, **Ansible**, and the **AWX Operator**. It deploys AWX on MicroK8s, provisions three SSH-enabled Linux containers as managed hosts, and includes a sample playbook that installs and configures nginx across different Linux distributions.

The AWX lifecycle is handled by `deploy-awx-operator.sh` and `destroy-awx-operator.sh`, while separate Docker Compose scripts manage the worker containers. AWX is accessed through a local port-forward and connects to the workers over SSH.

## Project Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│ Host machine                                                         │
│                                                                      │
│  ┌──────────────── MicroK8s (namespace: awx) ─────────────────────┐  │
│  │                                                                │  │
│  │  AWX Operator                                                  │  │
│  │       │ reconciles                                             │  │
│  │       ▼                                                        │  │
│  │  AWX custom resource (awx-demo)                                │  │
│  │       │                                                        │  │
│  │       ▼                                                        │  │
│  │  awx-demo-service:80                                           │  │
│  └───────┼────────────────────────────────────────────────────────┘  │
│          │                            │                             │
│          │ port-forward               │ Ansible over SSH            │
│          ▼                            ▼                             │
│  http://localhost:5000      ┌────────────────────────────────────┐  │
│                             │ Docker Compose workers             │  │
│                             │ fedora-server   host port 2201     │  │
│                             │ ubuntu-server   host port 2202     │  │
│                             │ debian-server   host port 2203     │  │
│                             └────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

The public key generated in `workers/` is mounted into each worker's `authorized_keys`. The matching private key is registered in AWX as a Machine credential, allowing AWX to run playbooks against all three containers.

## Project Structure

```
awx-operator-lab/
├── README.md
├── .gitignore
├── deploy-awx-operator.sh       # Installs the operator, creates AWX, and prints access details
├── destroy-awx-operator.sh      # Removes AWX resources and the cloned operator directory
├── kustomization.yaml           # AWX Operator source, image overrides, and namespace
├── awx-demo.yml                 # AWX custom resource with a NodePort service
├── workers/
│   ├── docker-compose.yml       # SSH workers, published ports, and private network
│   ├── deploy_services.sh       # Generates an SSH key pair and starts the workers
│   ├── destroy_services.sh      # Removes workers, images, volumes, and generated keys
│   ├── fedora/Dockerfile        # Fedora worker with SSH, sudo, and Python
│   ├── ubuntu/Dockerfile        # Ubuntu worker with SSH and sudo
│   └── debian/Dockerfile        # Debian worker with SSH, sudo, and Python
└── playbooks/
    ├── install_nginx.yml        # Cross-distribution nginx installation and configuration
    └── templates/
        ├── index.html.j2        # Sample web page
        └── nginx.conf.j2        # Sample nginx virtual host
```

The `awx-operator/` directory and the `workers/rsa_lab*` key files are generated at runtime and are intentionally not part of the repository structure.

## Features

- **Automated AWX deployment:** Clones AWX Operator `2.19.1`, installs its manifests with Kustomize, waits for the AWX CRD, and creates the `awx-demo` instance.
- **Ready-to-use access details:** Waits for the AWX service and admin-password Secret, then prints the port-forward command and generated admin password.
- **Multi-distribution managed hosts:** Provides Fedora, Ubuntu, and Debian containers with SSH users and passwordless sudo.
- **Generated SSH authentication:** Creates a 4096-bit RSA key pair for the lab and mounts the public key into every worker.
- **Sample end-to-end automation:** Installs nginx with the appropriate package manager, deploys templated content and configuration, and starts or reloads the service.
- **Repeatable cleanup:** Removes Kubernetes resources, worker containers, generated images, volumes, cloned files, and SSH keys.

## Prerequisites

Before deploying the lab, ensure the following tools are available:

| Tool | Purpose |
| --- | --- |
| [MicroK8s](https://microk8s.io/docs/getting-started) | Runs the Kubernetes cluster and AWX workloads |
| Docker Engine with Compose v2 | Builds and runs the SSH worker containers |
| [Git](https://git-scm.com/downloads) | Clones the pinned AWX Operator release |
| OpenSSH client | Provides `ssh-keygen` for worker credentials |
| Bash and `base64` | Run the lifecycle scripts and decode the AWX admin password |

Enable the required MicroK8s add-ons:

```bash
microk8s enable dns
microk8s enable ingress
```

Allow your user to run `microk8s kubectl` without `sudo`:

```bash
sudo usermod -aG microk8s "$USER"
```

Log out and back in (or otherwise refresh your group membership) before continuing.

## Usage

Run the AWX commands from the repository root unless stated otherwise.

### Step 1 — Deploy AWX

```bash
bash deploy-awx-operator.sh
```

The script:

1. Replaces any existing `awx-operator/` directory with a fresh clone of tag `2.19.1`.
2. Copies the local AWX manifest and Kustomize configuration into that clone.
3. Applies the operator manifests and sets the current Kubernetes namespace to `awx`.
4. Waits for the AWX CRD, then applies `awx-demo.yml`.
5. Waits for the admin-password Secret and AWX Service, then prints the admin password and access command.

Monitor the workloads until they are ready:

```bash
microk8s kubectl get pods -n awx --watch
```

> **Note:** AWX can take up to 10 minutes to become fully available after its pods start running, depending on the resources available to MicroK8s.

### Step 2 — Connect to AWX

In a separate terminal, start the port-forward:

```bash
microk8s kubectl port-forward -n awx svc/awx-demo-service 5000:80
```

Open [http://localhost:5000](http://localhost:5000) and log in with username `admin` and the password printed by the deployment script.

If you need to retrieve the password again:

```bash
microk8s kubectl get secret -n awx awx-demo-admin-password \
  -o jsonpath='{.data.password}' | base64 --decode
echo
```

### Step 3 — Start the Worker Containers

```bash
bash workers/deploy_services.sh
```

This generates `workers/rsa_lab` and `workers/rsa_lab.pub`, builds the worker images, and starts the containers. The public key is mounted into each container, while the private key remains on the host for use as an AWX credential.

Confirm that all three workers are running:

```bash
docker compose -f workers/docker-compose.yml ps
```

### Step 4 — Configure AWX and Run the Sample Playbook

1. **Create a Machine credential.** Copy the contents of `workers/rsa_lab` into the credential's **SSH Private Key** field.
2. **Create an inventory.** Add one host for each worker using the values below:

   | Host | `ansible_host` | `ansible_port` | `ansible_user` |
   | --- | --- | --- | --- |
   | `fedora-server` | IP address of the host running Docker | `2201` | `fedora` |
   | `ubuntu-server` | IP address of the host running Docker | `2202` | `ubuntu` |
   | `debian-server` | IP address of the host running Docker | `2203` | `debian` |

   The equivalent host variables are:

   ```yaml
   ansible_host: <HOST_IP>
   ansible_port: <CONTAINER_PORT>
   ansible_user: <CONTAINER_USER>
   ansible_connection: ssh
   ```

   > **Important:** Use an address that is reachable from the AWX pods. `localhost` and `127.0.0.1` refer to the AWX pod itself, not to the host running Docker.

3. **Create a Project.** Use a Git URL containing this repository as the source control URL.
4. **Create a Job Template.** Select the inventory and Machine credential created above, then choose `playbooks/install_nginx.yml` as the playbook.
5. **Launch the Job Template.** The playbook prints each container hostname and configures nginx using `apt` on Ubuntu/Debian or `dnf` on Fedora.

### Step 5 — Destroy the Lab

From the repository root:

```bash
# Remove AWX resources and the cloned operator directory
bash destroy-awx-operator.sh

# Remove worker containers, images, volumes, and generated SSH keys
bash workers/destroy_services.sh
```

## Scripts

- [`deploy-awx-operator.sh`](deploy-awx-operator.sh): Performs the complete AWX Operator and AWX custom-resource deployment.
- [`destroy-awx-operator.sh`](destroy-awx-operator.sh): Deletes the AWX custom resource first, removes the operator resources, and then deletes the local clone.
- [`workers/deploy_services.sh`](workers/deploy_services.sh): Generates fresh lab SSH keys and starts the Docker Compose workers. It can be run from any directory.
- [`workers/destroy_services.sh`](workers/destroy_services.sh): Runs Compose teardown with image and volume removal, then deletes the generated key pair.

## Requirements

### Lab Defaults

| Setting | Value | Source |
| --- | --- | --- |
| Kubernetes platform | MicroK8s | Deployment and teardown scripts |
| AWX Operator version | `2.19.1` | `deploy-awx-operator.sh`, `kustomization.yaml` |
| Kubernetes namespace | `awx` | `kustomization.yaml` |
| AWX resource name | `awx-demo` | `awx-demo.yml` |
| AWX Service | `awx-demo-service` (`NodePort`) | Generated by the AWX Operator |
| Local AWX URL | `http://localhost:5000` | Port-forward command |
| AWX username | `admin` | AWX default administrator |
| Worker network | `172.18.0.0/16` | `workers/docker-compose.yml` |
| Sample nginx domain | `devops.com.co` | `playbooks/install_nginx.yml` |

### Worker Endpoints

| Container | Internal address | Host SSH port | User |
| --- | --- | --- | --- |
| `fedora-server` | `172.18.0.2:22` | `2201` | `fedora` |
| `ubuntu-server` | `172.18.0.3:22` | `2202` | `ubuntu` |
| `debian-server` | `172.18.0.4:22` | `2203` | `debian` |

The internal addresses are on the Docker Compose network. Use the host IP and published SSH ports when configuring AWX, unless your cluster has a different route to the Compose network.

## Customization

- **AWX service exposure:** Change `spec.service_type` in [`awx-demo.yml`](awx-demo.yml). The supplied value is `nodeport`; the usage instructions rely on port-forwarding and work independently of the published NodePort.
- **Operator version:** Update the clone tag in `deploy-awx-operator.sh` and both the remote `ref` and operator image `newTag` in `kustomization.yaml` so all three references stay aligned.
- **Worker networking:** Change published ports, static IP addresses, or the Compose subnet in `workers/docker-compose.yml`, then update the AWX host variables accordingly.
- **Worker users:** Modify the relevant Dockerfile and Compose volume mount together if you rename a worker user.
- **Sample website:** Change the `domain` variable in `playbooks/install_nginx.yml` and adjust the templates in `playbooks/templates/` as needed.
- **Additional automation:** Add playbooks under `playbooks/`, sync the AWX Project, and select the new playbook path in a Job Template.

For more AWX deployment options, see the official [AWX Operator basic installation guide](https://docs.ansible.com/projects/awx-operator/en/latest/installation/basic-install.html).

## Notes

- `deploy-awx-operator.sh` deletes and reclones an existing `awx-operator/` directory. Do not store local changes there.
- Run `destroy-awx-operator.sh` before manually deleting `awx-operator/`; the teardown script uses its manifests to remove the cluster resources.
- Starting the workers again regenerates their SSH key pair. Update the AWX Machine credential with the new private key before running more jobs.
- Keep `workers/rsa_lab` private. These passwordless-sudo workers and generated credentials are intended only for an isolated local lab.
- `workers/destroy_services.sh` removes the Compose-built images and volumes in addition to the containers and keys.
- Ensure the host firewall and MicroK8s networking allow AWX pods to reach the host's TCP ports `2201`–`2203`.

## Authors

- [@RecursiveDeveloper](https://github.com/RecursiveDeveloper)

## License

[MIT](https://choosealicense.com/licenses/mit/)
