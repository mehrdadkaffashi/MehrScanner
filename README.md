# MehrScanner v1.0.0

MehrScanner is a fast Windows desktop and CLI Cloudflare clean-IP scanner built for modern **Xray-core (VLESS)** configurations.

It supports both **TLS** and **non-TLS** Cloudflare ports and modern Xray transports—including **WebSocket (`ws`)**, **HTTPUpgrade (`httpupgrade`)**, **XHTTP (`xhttp`)**, **gRPC (`grpc`)**, **TCP/Raw** (including `headerType=http`), and **REALITY / XTLS**—combining a fast Stage 1 pre-filter with live Stage 2 **Xray-core** tunnel validation and speed testing.

## Highlights

- **Modern zero-dependency Windows GUI**: Built-in **Midnight Dark**, **Obsidian**, and **Modern Light** themes with crisp Windows DPI scaling and native dark titlebar—no `pip install` required.
- **Live Stage 1 $\rightarrow$ Stage 2 pipeline**: IPs passing Stage 1 (under your max latency threshold, e.g., `700 ms`) appear immediately in **Validated candidates** as `Testing...` and are validated live by Xray-core while Stage 1 continues.
- **Side-by-side latency comparison**: Compare **Ping (S1)** (direct Stage 1 handshake latency) next to **Real Delay** (end-to-end Xray tunnel latency), plus **Download** and **Upload** speeds.
- **Smart previous-scan IP reuse**: Automatically prioritizes up to 500 previously Xray-validated and clean IPs from recent scans in `out\scans\` before exploring fresh Cloudflare ranges.
- **Automatic Cloudflare IPv4 discovery**: Fetches live AS13335 IPv4 prefixes from RIPE NCC (including `/24` ranges outside the smaller shared-proxy list), with fallback to Cloudflare's official IPv4 list and a built-in copy.
- **Auto-managed Xray-core**: Automatically downloads the official Windows 64-bit `xray.exe` into `tools\xray\` without touching your global Windows `PATH`.

## Requirements & Quick Start

- **OS**: Windows 10/11
- **Python**: Python 3.10 or newer (standard installer with Tkinter)
- **Dependencies**: None required.

Double-click **`Start_MehrdadScaner.vbs`** to launch the desktop app without a console window (or run `Start_MehrdadScaner.bat` / `python .\mehrdadscaner_gui.py` to see console output).

## How It Works

### Stage 1: Fast Protocol-Aware Pre-Filter
For each candidate `IP:port`, Stage 1 checks only what your VLESS config actually uses:

| Config Type | Stage 1 Check |
| :--- | :--- |
| **TLS + WS / HTTPUpgrade** | TCP connect $\rightarrow$ TLS handshake (SNI + cert/SAN verification) $\rightarrow$ Upgrade request on your `host` & `path` |
| **Non-TLS + WS / HTTPUpgrade** (ports `80, 8080, 8880, 2052, 2082, 2086, 2095`) | TCP connect $\rightarrow$ Plaintext Upgrade request on your `host` & `path` |
| **TLS + XHTTP / gRPC / TCP** | TCP connect $\rightarrow$ TLS handshake (SNI + cert/SAN verification) |
| **Non-TLS + TCP / HTTP** | TCP connect $\rightarrow$ HTTP request verifying Cloudflare headers (`Server: cloudflare` / `cf-ray`) |
| **REALITY / XTLS** | TCP connect pre-filter (full handshake verified by Xray in Stage 2) |

When Stage 2 is not streaming live, an automatic median-based recheck pass re-probes top Stage 1 hits to filter out jittery IPs before Xray validation.

### Stage 2: Real Xray-core Validation & Speed Test
Stage 2 starts local `xray.exe` instances with active port-readiness polling (supporting `ws`, `httpupgrade`, `xhttp`, `grpc`, `tcp/raw` with `headerType=http`, `tls`, `reality`, `flow`, `finalmask`, `packetEncoding`, and WebSocket early data), then measures:

1. **Real Delay**: End-to-end HTTP `generate_204` latency through the VLESS tunnel.
2. **Download / Upload Mbps**: Optional transfer speed test (GUI defaults to `100 KB` download / `50 KB` upload; CLI defaults to `10 MB` / `10 MB`, configurable via `--download-bytes` and `--upload-bytes`).

## Windows App Guide

1. **Paste your VLESS config** (the app remembers your last config automatically).
2. **Adjust scan criteria** (e.g., `Max latency for clean (ms)` = `700`, `Parallel checks` = `96`, `IPs to validate` = `500`).
3. **Click Start Scan**:
   - Previously validated IPs from `out\scans\` are checked first, followed by Cloudflare IPv4 ranges.
   - Clean hits appear in **Phase 1 clean IPs** and immediately flow into **Validated candidates** as `Testing...` with their **Ping (S1)**.
   - Xray fills in **Real Delay**, **Download**, and **Upload** live; failed/timed-out IPs are automatically cleared from **Validated candidates**.
4. **Independent stage controls**:
   - **Stop Stage 1**: Stops discovering new IPs while Stage 2 continues validating all queued clean IPs.
   - **Stop Stage 2**: Stops remaining Xray tests while keeping all completed results.
   - **Re-run Stage 2**: Re-validates the current scan's clean IPs with Xray (`--skip-stage1`) without re-running Stage 1.
   - **Rescan**: Re-runs both Stage 1 and Stage 2 on IPs from any previous scan selected in **Previous scans**.
   - **Specific IPs/CIDRs + Start Target Test**: Test one or more specific IPv4 addresses or CIDRs (e.g., `8.34.146.1, 8.6.112.0/24`) directly without random discovery.
   - **Fast local mode**: Boosts Stage 1 to at least `192` parallel checks and `5,000` candidates per batch with `0` delay. Use **only** when your VPN/TUN/proxy is turned off.

## Command Line Usage

Run a default batch (`2,000` candidates, concurrency `96`) using your config's port:

```powershell
python .\mehrdadscaner.py --config "vless://YOUR-UUID@example.com:2083?encryption=none&security=tls&sni=example.com&fp=chrome&type=ws&host=example.com&path=%2Fyour-path#example"
```

Run Stage 1 + Stage 2 Xray validation:

```powershell
python .\mehrdadscaner.py --config "YOUR_VLESS_URL" --xray --stage2-count 100 --xray-concurrency 4
```

Stream Stage 2 live while Stage 1 scans:

```powershell
python .\mehrdadscaner.py --config "YOUR_VLESS_URL" --xray --xray-during-scan --stop-after-hits 150
```

Scan common Cloudflare TLS ports or non-TLS HTTP ports:

```powershell
python .\mehrdadscaner.py --config "YOUR_TLS_VLESS_URL" --ports common --xray
python .\mehrdadscaner.py --config "YOUR_NON_TLS_VLESS_URL" --ports http --xray
```

Skip Stage 1 and re-run Stage 2 on previously saved hits in `out`:

```powershell
python .\mehrdadscaner.py --config "YOUR_VLESS_URL" --xray --skip-stage1 --out .\out\scans\YOUR_SCAN_FOLDER
```

Interactive step-by-step setup:

```powershell
python .\mehrdadscaner.py --interactive
```

Safety & egress protection:

```powershell
python .\mehrdadscaner.py --config "YOUR_VLESS_URL" --require-direct-egress --expected-egress-ip "YOUR_HOME_PUBLIC_IP"
python .\mehrdadscaner.py --config "YOUR_VLESS_URL" --safe
```

## Output Files

Each GUI run saves into a timestamped folder under `out\scans\scan-YYYY-MM-DD-HHMMSS\` (CLI defaults to `out\`):

- `hits.csv` / `hits.jsonl`: Live Stage 1 clean hits written as they are found
- `results.csv` / `results.json`: Full Stage 1 results
- `clean_candidates.txt`: Stage 1 clean IPs sorted fastest to slowest
- `vless_top_configs.txt`: Ready-to-import VLESS links from Stage 1
- `xray_validated.csv` / `xray_validated.json`: Stage 2 Xray latency, download Mbps, upload Mbps, and status
- `xray_validated_ips.txt` / `valid_ips.txt`: Working Xray-validated IPs
- `vless_xray_validated_configs.txt`: Ready-to-import VLESS links for top Xray-validated IPs
