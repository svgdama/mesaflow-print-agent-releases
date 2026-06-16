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

## Configure A USB Printer With CUPS

CUPS is recommended for USB receipt printers because it owns the USB connection,
queues jobs atomically, and passes data through the kernel printing subsystem.

Install and start CUPS:

```bash
sudo apt update
sudo apt install cups cups-client
sudo systemctl enable --now cups
```

Plug in the printer, then find its USB URI:

```bash
lpinfo -v | grep -i usb
```

Look for a line like this and copy the full URI:

```text
direct usb://Elgin/i8?serial=XXXXXXXX
```

Allow ESC/POS binary data to pass through CUPS without driver conversion:

```bash
echo "application/octet-stream application/vnd.cups-raw 0 -" | \
  sudo tee -a /etc/cups/mime.convs

sudo systemctl restart cups
```

Create a printer queue. Replace the USB URI with the one from `lpinfo -v`:

```bash
sudo lpadmin -p elgin-i8 -E \
  -v "usb://Elgin/i8?serial=XXXXXXXX"
```

Verify that the queue is enabled:

```bash
lpstat -p elgin-i8
```

Send a small raw test print:

```bash
echo "MesaFlow OK" | lp -d elgin-i8 -o raw -
```

If the user running the agent cannot submit print jobs, add it to `lpadmin`,
then log out and back in:

```bash
sudo usermod -aG lpadmin "$USER"
```

When running the MesaFlow print agent with this queue, use
`-printer-type cups` and the CUPS queue name as `-printer-device`:

```bash
/usr/local/bin/print-agent \
  -api-url https://your-mesaflow-server.com \
  -api-token YOUR_PRINT_AGENT_TOKEN \
  -printer-type cups \
  -printer-device elgin-i8 \
  -poll-interval 5s
```

## Save Configuration In An Environment File

Store the API token and printer settings in a root-owned environment file. This
keeps secrets out of shell history and out of this public repository.

```bash
sudo tee /etc/mesaflow-print-agent.env >/dev/null <<'EOF'
API_URL=https://your-mesaflow-server.com
API_TOKEN=YOUR_PRINT_AGENT_TOKEN
PRINTER_TYPE=cups
PRINTER_DEVICE=elgin-i8
POLL_INTERVAL=5s
EOF

sudo chown root:root /etc/mesaflow-print-agent.env
sudo chmod 0600 /etc/mesaflow-print-agent.env
```

Replace `API_URL`, `API_TOKEN`, and `PRINTER_DEVICE` with your actual MesaFlow
server URL, print-agent token, and CUPS queue name.

## Install As A Systemd Service

Create a systemd unit that reads `/etc/mesaflow-print-agent.env` and starts the
agent automatically when Ubuntu boots:

```bash
sudo tee /etc/systemd/system/mesaflow-print-agent.service >/dev/null <<'EOF'
[Unit]
Description=MesaFlow Print Agent
After=network-online.target cups.service
Wants=network-online.target

[Service]
Type=simple
EnvironmentFile=/etc/mesaflow-print-agent.env
ExecStart=/usr/local/bin/print-agent \
  -api-url ${API_URL} \
  -api-token ${API_TOKEN} \
  -printer-type ${PRINTER_TYPE} \
  -printer-device ${PRINTER_DEVICE} \
  -poll-interval ${POLL_INTERVAL}
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

Enable and start the service:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mesaflow-print-agent
sudo systemctl status mesaflow-print-agent
```

`enable --now` starts the service immediately and also makes it start
automatically after an OS restart.

Follow the logs:

```bash
journalctl -u mesaflow-print-agent -f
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
