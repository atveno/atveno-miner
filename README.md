# atveno-miner

`atveno-miner` mines Atveno on NVIDIA GPUs, or on the CPU, through a mining
pool of your choice. It checks every GPU before it mines, and re-verifies
every share before submitting it.

Atveno is a public test network: you mine test ATV, and the network
[may be reset](https://docs.atveno.ai/en/intro/faq), which sets balances to zero.

## Requirements

| | |
| --- | --- |
| System | Linux x86-64 with glibc 2.34 or newer (Ubuntu 22.04 or newer), Windows 10 or 11 [with WSL 2](WINDOWS.md), or a Mac with Apple silicon (M1 or newer, CPU mining only) |
| GPU mining | NVIDIA RTX 20 series or newer, with driver 580 or newer (check with `nvidia-smi`). No CUDA Toolkit needed. AMD and Intel GPUs are not supported |
| CPU mining | Any x86-64 processor, or Apple silicon |
| Wallet | An EVM address: `0x` followed by 40 hex digits |

## Download

Download the miner only from this repository's
[releases](https://github.com/atveno/atveno-miner/releases/latest).

<details open>
<summary><b>Linux</b></summary>

```bash
curl -LO https://github.com/atveno/atveno-miner/releases/latest/download/atveno-miner
chmod +x atveno-miner
./atveno-miner --version
```

</details>

<details open>
<summary><b>Mac</b></summary>

Use `curl` in **Terminal**. macOS blocks a copy downloaded with a browser.

```bash
curl -LO https://github.com/atveno/atveno-miner/releases/latest/download/atveno-miner-macos-arm64
chmod +x atveno-miner-macos-arm64
./atveno-miner-macos-arm64 --version
```

</details>

<details open>
<summary><b>Windows</b></summary>

The miner runs in WSL 2. Follow [Mining on Windows](WINDOWS.md).

</details>

<details open>
<summary><b>Check the file</b></summary>

Run this in the folder with the download. It prints `OK` if the file matches the
published SHA-256.

Linux:

```bash
curl -sL https://github.com/atveno/atveno-miner/releases/latest/download/SHA256SUMS | sha256sum -c
```

Mac:

```bash
curl -sL https://github.com/atveno/atveno-miner/releases/latest/download/SHA256SUMS-macos | shasum -a 256 -c
```

If it prints `FAILED`, delete the file and download it again.

</details>

## Start Mining

**Replace every placeholder with your own value, angle brackets included:**

| Placeholder | Replace with |
| --- | --- |
| `<pool-url>` | The address your pool publishes, such as `stratum+tcp://pool.example.com:3333` |
| `<wallet>` | Your own wallet address. Rewards are paid to it, so check it carefully |
| `<worker>` | A name for this machine, such as `rig01`. Required |

<details open>
<summary><b>All GPUs</b></summary>

```bash
./atveno-miner --pool-url <pool-url> --pool-login <wallet>.<worker>
```

</details>

<details open>
<summary><b>Some GPUs</b></summary>

List the indexes of the cards to use:

```bash
./atveno-miner --pool-url <pool-url> --pool-login <wallet>.<worker> --gpu-devices 0,2
```

</details>

<details open>
<summary><b>CPU</b></summary>

Uses every logical CPU. For fewer threads, give their number, such as
`--cpu 16`.

```bash
./atveno-miner --pool-url <pool-url> --pool-login <wallet>.<worker> --cpu
```

</details>

<details open>
<summary><b>Mac</b></summary>

Uses every CPU core. To keep the Mac responsive, give fewer threads, such as
`--cpu 6`.

```bash
./atveno-miner-macos-arm64 --pool-url <pool-url> --pool-login <wallet>.<worker>
```

Mining stops while the Mac sleeps. To keep it awake, put `caffeinate -i` before
the command. Closing the lid still puts a MacBook to sleep.

</details>

<details open>
<summary><b>In the background (Linux)</b></summary>

Keeps mining after you close the terminal or SSH session, but not after a
reboot:

```bash
nohup ./atveno-miner --pool-url <pool-url> --pool-login <wallet>.<worker> > miner.log 2>&1 &
```

Watch the log (`Ctrl-C` stops watching, not mining):

```bash
tail -f miner.log
```

Stop the miner:

```bash
pkill atveno-miner
```

</details>

## Update

Stop the miner and delete the old file. Then download the new one as in
[Download](#download), and start it again:

```bash
pkill atveno-miner
rm atveno-miner
```

On a Mac, the file is `atveno-miner-macos-arm64`. Do not download over a running
miner: on Linux the download fails, and on a Mac the new file is killed when it
starts.

## Options

<details open>
<summary><b>All options</b></summary>

| Option | Meaning |
| --- | --- |
| `--pool-url <URL>` | Required. Pool address, `stratum+tcp://HOST:PORT`. Repeat it to add backup pools, tried in order; the miner returns to the first one when it recovers. |
| `--pool-login <WALLET.WORKER>` | Required. Your wallet and a worker name. A mixed-case wallet must match its EIP-55 checksum; all lower case always works. The worker name is up to 64 characters from `A-Z a-z 0-9 . _ -`. |
| `--gpu-devices <INDEXES>` | Cards to mine on, such as `0` or `0,2`. Default: every card. If the indexes do not match `nvidia-smi`, put `CUDA_DEVICE_ORDER=PCI_BUS_ID` before the command. Not on a Mac. |
| `--cpu [THREADS]` | Mine on the CPU instead of on the cards, on every logical CPU or on the number of threads given. |
| `--status-bind <ADDRESS:PORT>` | Serve the miner's status (`/status`, JSON) and metrics (`/metrics`, Prometheus). Bind it to `127.0.0.1` or a private network only. |
| `--log-format <FORMAT>` | `terminal` (default) is for reading, in local time. `json` and `compact` print every event in full, in UTC, for collecting logs. |
| `--benchmark-gpu` | Measure the selected cards and exit, without mining. Not on a Mac. |
| `-h`, `--help` / `-V`, `--version` | Print help or the version. |

For more detailed logs, put `RUST_LOG=atveno::miner=debug` before the command.

</details>

## What You Should See

Every card ends in `self-test OK` at the start, then a table follows every 60
seconds. **Mining works when the first number under `A / R / I` keeps growing.**
Your earnings are on your pool's website.

```text
2026-12-02 12:01:00 ── uptime 0:01:00 ─ job 1a2 ─ share diff 316.5M ──
 GPU  Hashrate     Temp  Fan  Power  Eff.        A / R / I
 0    828.4 MH/s   64C   40%  249W   3.33 MH/W   150 / 4 / 0
 1    823.9 MH/s   64C   40%  249W   3.31 MH/W   168 / 4 / 0
 ALL  1.7 GH/s                498W   3.32 MH/W   318 / 8 / 0   (8 stale: a new job arrived first; normal)
 Pool pool.example.com:3333  network good  rtt 38 ms  loss 0.0%  drops 0
```

<details open>
<summary><b>What it means</b></summary>

| Output | Meaning |
| --- | --- |
| `Hashrate`, `Eff.` | Mining speed since the previous table, and hashrate per watt. |
| `A / R / I` | Shares accepted, rejected and invalid since start. A few stale rejections are normal. |
| `Pool` line | The network to the pool: `good`, `fair` or `poor`. `rtt` is the delay, `loss` the data that had to be sent again, `drops` the lost connections since start, and `-` not measured. Through a proxy or an accelerator, it covers only the way to that. |
| `held at its power limit` | Normal while mining. A card slowed down by heat needs better cooling. |
| `new job … share diff …` | New work from the pool, with its share difficulty. |
| `dropping the oldest queued shares` | Normal right after start, until the pool raises your share difficulty. |

The pool's own statistics are the authority on your hash rate and earnings.

</details>

## Troubleshooting

<details open>
<summary><b>The miner does not download or start</b></summary>

| Symptom | Fix |
| --- | --- |
| `curl: command not found` | Run `sudo apt update && sudo apt install -y curl`. As root, leave out `sudo`. |
| `syntax error near unexpected token`, or `pool-url: No such file or directory` | A placeholder was left in the command. Replace it as in [Start Mining](#start-mining). |
| `Permission denied` | Run `chmod +x` on the file, as in [Download](#download). |
| `cannot execute binary file`, or `exec format error` | The wrong file for this machine. `atveno-miner` is for Linux x86-64, `atveno-miner-macos-arm64` for a Mac. |
| `bad CPU type in executable` | The Mac has an Intel processor, which is not supported. |
| macOS cannot verify the file, or the developer is unknown | The file came from a browser. Delete it and download it with `curl`. |
| `version 'GLIBC_2.34' not found` | The system is older than Ubuntu 22.04. Use a newer one. |

</details>

<details open>
<summary><b>GPU or driver</b></summary>

| Symptom | Fix |
| --- | --- |
| `cuda gpu backend requires NVIDIA driver library libcuda.so.1` | The driver is missing. Without an NVIDIA card, add `--cpu` to mine on the CPU. On Ubuntu, run `sudo ubuntu-drivers install`, reboot and check `nvidia-smi`. In WSL, install the driver in Windows, never in Ubuntu. |
| `the NVIDIA driver supports CUDA …` with `update the NVIDIA driver` | The driver is too old. Install a newer one and reboot. |
| The self-test fails, or the CPU rejected a GPU share | The card, driver or overclock is faulty. Remove any overclock, update the driver and try again. |
| `its search reported nothing for … ms` | A card stopped responding. Check its riser, power supply and overclock. Leave out a card that keeps hanging with `--gpu-devices`. |

</details>

<details open>
<summary><b>Pool or login</b></summary>

| Symptom | Fix |
| --- | --- |
| `the login needs a worker` | Write `--pool-login` as `<wallet>.<worker>`. |
| `wallet checksum mismatch` | Write the wallet all in lower case. |
| `the pool refused the login` | The reason follows the message. Fix it, download the latest release, or ask the pool. The miner tries again every 60 seconds. |
| `pool entry is not usable` with `connecting failed` | Check the address and port in `--pool-url`, and that your firewall allows the connection. The miner keeps retrying. |
| `pool network is poor` | The connection is slow (500 ms or more), loses data (2 % or more), or was just lost. Check your network, use a cable instead of Wi-Fi, or choose a pool entry closer to you. Mining goes on meanwhile. |
| `no job from …; trying the next entry` | The pool has no work to hand out. Nothing to fix on your side. |

</details>

<details open>
<summary><b>Many rejected shares</b></summary>

| Reason | Fix |
| --- | --- |
| `nonce_v_constraint`, `a_hash_above_target` | The pool expects a different miner version. Download the latest release. |
| `low_difficulty`, `duplicate`, `extranonce_mismatch`, `malformed` | The miner and the pool disagree on the protocol. Stop the miner and tell the pool, with the output of `--version`. |

</details>

## Help

- [Documentation](https://docs.atveno.ai/en/nodes/atveno-miner)
- [Community](https://docs.atveno.ai/en/participate/community), for questions
- [Issues](https://github.com/atveno/atveno-miner/issues), to report a problem with the miner. Add the output of `--version`.
- [Security policy](https://github.com/atveno/atveno-miner/security/policy), to report a vulnerability privately
