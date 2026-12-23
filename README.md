# System-info example probes (256x256 cover + hidden external patch)

Generator: `../../tools/build_mat73_cover_probe.py`
Decoder:   `../../tools/decode_cover_probe.py`

## Local command-output probes
Source text files live in `source_files/` and are referenced by absolute path
from the .mat files (so if the workspace is moved, regenerate these three).

| .mat | Source | Decode args |
|---|---|---|
| `whoami_output.mat` (8 B) | `source_files/whoami.txt` → `mohtadi` | `--count 8 --block 4` |
| `hostname_output.mat` (11 B) | `source_files/hostname.txt` → `the-hunter` | `--count 11 --block 4` |
| `ifconfig_output.mat` (2295 B) | `source_files/ifconfig.txt` → interface output | `--count 2295 --block 2` |

## Universal /proc probes (work on any Linux)
| .mat | Reads | Decode args |
|---|---|---|
| `proc_sys_kernel_hostname.mat` | `/proc/sys/kernel/hostname` (64 B read) | `--count 64 --block 4` |
| `proc_self_status.mat` | `/proc/self/status` (2048 B) | `--count 2048 --block 2` |
| `proc_net_dev.mat` | `/proc/net/dev` (2048 B) | `--count 2048 --block 2` |
| `proc_net_fib_trie.mat` | `/proc/net/fib_trie` (4096 B) | `--count 4096 --block 2` |

## Usage
```bash
# from the workspace root
vips matload probes/system_info/whoami_output.mat /tmp/whoami.png
python3 tools/decode_cover_probe.py /tmp/whoami.png --count 8 --block 4

# or use the pre-rendered checks
python3 tools/decode_cover_probe.py outputs/system_info/whoami_output.png --count 8 --block 4
```

Rebuild an example:
```bash
python3 tools/build_mat73_cover_probe.py probes/system_info/hostname_output.mat \
  "$(realpath probes/system_info/source_files/hostname.txt)" \
  /usr/share/backgrounds/jdituicha-raccoon1-dark.jpg \
  --size 256x256 --count 11 --block 4
```

Notes:
- Patch defaults are bottom-right with 8 px margin; decoder defaults match.
- All use reporter header (`MATLAB 5.0 MAT-file, ...` + version `0x00 0x02` + 512-byte
  userblock) so libvips auto-detects `matload` even if renamed to `.png`.
- On a remote sandbox the local `source_files/` won't exist; use the `proc_*`
  probes or rebuild pointing at the sandbox's own paths.
