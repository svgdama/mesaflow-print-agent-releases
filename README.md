# MesaFlow Print Agent Releases

Public binary releases for the MesaFlow print agent.

The print agent runs on the Linux machine connected to the receipt printer. It
polls the MesaFlow API for print jobs, sends ESC/POS bytes to the printer, and
marks jobs as printed or failed.

This repository contains release binaries only. The MesaFlow application source
code remains private.

## Install On Ubuntu

The printer server does not need GitHub CLI. It only needs `curl` and
`sha256sum`, which are available by default on most Ubuntu installs.

Download the latest Linux amd64 release:

```bash
cd /tmp

curl -fL -O https://github.com/svgdama/mesaflow-print-agent-releases/releases/latest/download/print-agent-linux-amd64
curl -fL -O https://github.com/svgdama/mesaflow-print-agent-releases/releases/latest/download/print-agent-linux-amd64.sha256

sha256sum -c print-agent-linux-amd64.sha256

sudo install -m 0755 print-agent-linux-amd64 /usr/local/bin/print-agent
```

If you want to install a specific version instead of the latest release, replace
`latest` with the release tag:

```bash
VERSION=v0.1.0

cd /tmp

curl -fL -O "https://github.com/svgdama/mesaflow-print-agent-releases/releases/download/${VERSION}/print-agent-linux-amd64"
curl -fL -O "https://github.com/svgdama/mesaflow-print-agent-releases/releases/download/${VERSION}/print-agent-linux-amd64.sha256"

sha256sum -c print-agent-linux-amd64.sha256

sudo install -m 0755 print-agent-linux-amd64 /usr/local/bin/print-agent
```

## Update An Existing Install

Download and install the newer release using the same commands above, then
restart the service:

```bash
sudo systemctl restart mesaflow-print-agent
sudo systemctl status mesaflow-print-agent
```

## Runtime Configuration

Do not put secrets in the binary or in this public repository. Configure the
MesaFlow API URL, print token, printer name, and printer connection on the
printer server through the service environment file or systemd unit.
