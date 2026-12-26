# Gentoo Multi-Target Binhost Builder (`./update`)

Builds architecture-specific Gentoo binary packages (`.gpkg.tar`) inside a single reusable Podman container while keeping the container's own Portage/system decoupled on a host-safe CPU target (`HOST_MARCH="native"` by default) so builds do not trigger `SIGILL` on hosts lacking target instruction sets like AVX-512.

## How It Works

- **Host/container isolation:** `host-etc-portage` configures the build container itself with `HOST_MARCH="native"` (`-march=native -mtune=native`) and shared `distfiles` and `gentoo` repository mounts.
- **Per-target configuration (`PORTAGE_CONFIGROOT`):** Each target `<march>` in `targets.list` (e.g., `tigerlake`) gets its own `repository/<target>/etc-portage` mounted at `/etc/portage-target/<target>/etc/portage` inside the worker container, with `make.conf` (`-march=<target> -mtune=<target>`), `make.profile`, `package.use/`, `package.accept_keywords/`, `package.mask`, and `sets/custom` (from `packages.list`).
- **Isolated target root & binpkgs (`ROOT` & `PKGDIR`):** Target merges target `repository/<target>/rootfs` (`/mnt/target-root/<target>`) and write binary packages to `repository/<target>/binpkgs` (`/var/cache/binpkgs/<target>`) without mutating the container's live `/` filesystem.

## Usage

```bash
./update [options]
```

| Option | Description |
| :--- | :--- |
| `--sync` | Sync the shared Gentoo repository (`emerge --sync --quiet`) before building |
| `--pretend` | Run `emerge --pretend` instead of building binary packages |
| `--target <march>` | Build only a single matching target from `targets.list` |
| `-h`, `--help` | Show help message |

### Common Commands

```bash
# Sync repository and build all targets in targets.list
./update --sync

# Preview dependency resolution and package list for one target
./update --pretend --target tigerlake

# Build only the tigerlake target
./update --target tigerlake
```

## Using on a Target System

Once `.gpkg.tar` binary packages are generated in `repository/<target>/binpkgs` (and served over HTTP/HTTPS or mounted locally on the target machine):

1. **Match `make.conf` and profile on the target system:** Ensure the target machine uses a compatible Gentoo profile and matching `CFLAGS`/`CXXFLAGS` (`-march=<target> -mtune=<target>`) so Portage treats matching binary packages as valid.
2. **Configure a `binhost` repository in `/etc/portage/binrepos.conf`:**

```ini
[gentoobuildenv-tigerlake]
priority = 9999
sync-uri = http://<binhost-host>/tigerlake
```

3. **Enable binpkg usage (`getbinpkg`):** Add `getbinpkg` (and `binpkg-request-signature` if signing packages) to `FEATURES` in `/etc/portage/make.conf`:

```bash
FEATURES="${FEATURES} getbinpkg"
```

4. **Install or update from binary packages:**

```bash
# Prefer binary packages and fall back to source if unavailable
emerge --getbinpkg --ask @world

# Or strictly use binary packages without falling back to source builds
emerge --getbinpkgonly --ask <package-atom>
```

## Required & Optional Files

- `targets.list` — Required. One target microarchitecture per line (e.g., `tigerlake`), `#` comments supported.
- `packages.list` — Required. Package atoms for the `@custom` set, mounted read-only into each target's `sets/custom`.
- `pre-build.common` and `pre-build.<target>` — Optional hook scripts executed inside the container before `emerge` runs for a target.
- `repository/<target>/etc-portage/` — Per-target Portage config (`make.conf`, `make.profile`, `package.use/*`, `package.accept_keywords/*`, `package.mask`, `sets/custom`).

## Operational Notes

- **Adding new targets:** Because volume mounts are attached when `gentoobuildenv-worker` is created, recreate the container (`podman rm -f gentoobuildenv-worker`) after adding new entries to `targets.list`.
- **Dependency cycles & `USE` flags:** If Portage reports a dependency cycle (such as `docutils` / `pillow` / `harfbuzz` / `glib`), add a temporary flag adjustment in `repository/<target>/etc-portage/package.use/` and test with `--pretend`.
- **Mapped UIDs in `rootfs`:** Files created inside `repository/<target>/rootfs` appear under subordinate UIDs (e.g., `165536`) due to rootless Podman user namespaces; use `podman unshare` when managing or removing those files directly on the host.
- **Long-running SSH builds:** Run `./update` inside `tmux` or `screen` (or `bg` + `disown -h` before `exit`) so disconnecting from SSH does not interrupt an active build.
