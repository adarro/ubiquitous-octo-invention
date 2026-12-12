## Solution: Fix WSL 1 vs WSL 2 Detection in DevContainers

The issue is that the VS Code devcontainers extension incorrectly detects WSL 1 instead of WSL 2 when using podman (rootless) on WSL 2. This is a known issue documented in the [VS Code devcontainers repository #1506](https://github.com/microsoft/vscode-dev-containers/issues/1506).

### Root Cause
The WSL detection mechanism in devcontainers checks for specific filesystem and environment properties. When running rootless podman without proper WSL configuration, these properties can cause the detector to misidentify the environment as WSL 1, even when running WSL 2 (confirmed by `/proc/version` showing `microsoft-standard-WSL2`).

### Required Fixes

#### 1. Update `/etc/wsl.conf`
Add `command="mount --make-rshared /"` under the `[boot]` section. This enables shared filesystem mounting critical for rootless containers.

**Run from Windows (PowerShell or CMD as admin), or via Windows terminal:**
```powershell
# Create or update ~./wslconfig (optional, for WSL 2 settings)
notepad ~/.wslconfig
# Or directly modify the WAL distribution config
# The /etc/wsl.conf needs to be modified - this may require Windows admin
```

**Alternative - add to existing /etc/wsl.conf** (if you have access):
```ini
[boot]
systemd=true
command="mount --make-rshared /"

[user]
default=geek
```

#### 2. Add XDG_RUNTIME_DIR to `~/.bashrc`
This is critical for rootless podman container operations:

```bash
if [[ -z "$XDG_RUNTIME_DIR" ]]; then
  export XDG_RUNTIME_DIR=/run/user/$UID
  if [[ ! -d "$XDG_RUNTIME_DIR" ]]; then
    export XDG_RUNTIME_DIR=/tmp/$USER-runtime
    if [[ ! -d "$XDG_RUNTIME_DIR" ]]; then
      mkdir -m 0700 "$XDG_RUNTIME_DIR"
    fi
  fi
fi
```

Add this to the end of your `~/.bashrc` file.

#### 3. Configure podman for rootless

```bash
mkdir -p ~/.config/containers
cp /usr/share/containers/containers.conf ~/.config/containers/
sed -i 's|#cgroup_manager = "systemd"|cgroup_manager = "cgroupfs"|g' ~/.config/containers/containers.conf
sed -i 's|#events_logger = "journald"|events_logger = "file"|g' ~/.config/containers/containers.conf
sed -i 's|#\(log_driver = "k8s-file"\)|\1|g' ~/.config/containers/containers.conf
```

#### 4. Restart WSL

```bash
wsl --shutdown
```
---
**Then close and reopen VS Code, and rebuild/reopen the devcontainer.**
---
#### 5. VS Code Settings (if needed)
If the issue persists, try these settings in VS Code (`Ctrl+,` > Settings):
- Search for "Remote-WSL: Execute in WSL" and enable it
- Or add to `settings.json`:
```json
"remotewsl.executeInWSL": true
```

### Why This Works
- `mount --make-rshared /` enables the shared filesystem mount that WSL 2 uses, which the devcontainer detector requires
- `XDG_RUNTIME_DIR` provides the runtime directory needed for rootless container managers like podman
- Together, these ensure the detector correctly identifies WSL 2 instead of WSL 1

### Project Specifics
This project uses the Home Assistant devcontainer image `ghcr.io/home-assistant/devcontainer:5-apps`. The WSL detection issue is separate from the application configuration - it's an infrastructure-level detection problem that affects all devcontainers running on WSL with rootless podman.

Once you apply these fixes and restart WSL, the "MessageBox claiming I am running WSL 1 and WSL 2 is required" should no longer appear, and your devcontainer should open successfully.