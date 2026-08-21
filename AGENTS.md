# ansible-role-nginx

Installs Nginx on RedHat/CentOS, Debian/Ubuntu, Archlinux, FreeBSD or OpenBSD servers.

## Architecture in a paragraph

Each OS family needs a different package source and service name for Nginx, so the role isolates that variance into per-family vars and setup tasks and keeps everything else — vhost management, `nginx.conf` generation, service start — common. The entry point, `tasks/main.yml`, loads `vars/<ansible_os_family>.yml` for OS-specific facts (paths, package name, service user), dispatches to the matching `tasks/setup-<OS>.yml` to install the package, then runs the shared `tasks/vhosts.yml` and templates `nginx.conf` from `templates/nginx.conf.j2`. Vhost definitions come from the `nginx_vhosts` list in `defaults/main.yml`; each entry renders through `templates/vhost.j2` (or a per-vhost override) into its own file under the OS's vhost directory. The role has no dependencies (`meta/main.yml`) and nothing in this repo depends on it — it's a leaf role, consumed by a playbook that lists it in `roles:`.

## File map

```
defaults/main.yml        # all role variables and their defaults; the vhost/upstream examples live here as comments
handlers/main.yml        # restart nginx, reload nginx, validate nginx configuration (nginx -t)
meta/main.yml            # Galaxy metadata: supported platforms, no role dependencies
molecule/default/        # test scenario: molecule.yml (Docker driver, yamllint + ansible-lint), playbook.yml (converge), tests/test_default.py (testinfra checks)
tasks/
  main.yml                 # entry point: load OS vars, dispatch setup-<OS>.yml, run vhosts.yml, template nginx.conf, start service
  setup-RedHat.yml          # enables the Nginx yum repo, installs via yum
  setup-Ubuntu.yml          # Ubuntu only, runs before setup-Debian.yml: adds the Nginx PPA when nginx_ppa_use is set
  setup-Debian.yml          # installs via apt, honors nginx_default_release; runs for Debian and Ubuntu alike
  setup-FreeBSD.yml         # installs via pkgng
  setup-OpenBSD.yml         # installs via pkg_add
  setup-Archlinux.yml       # installs via pacman
  vhosts.yml                # renders/removes vhost config files from nginx_vhosts, removes the default vhost and legacy vhosts.conf
templates/
  nginx.conf.j2             # main nginx.conf, driven by the nginx_* defaults
  nginx.repo.j2             # RedHat-only yum repo definition
  vhost.j2                  # per-vhost server block template
vars/
  RedHat.yml, Debian.yml, Ubuntu.yml*, FreeBSD.yml, OpenBSD.yml, Archlinux.yml  # per-OS paths, package name, service user
                                                                                # (*Ubuntu falls through to Debian.yml — no separate Ubuntu.yml)
.travis.yml               # CI: renames the checkout to geerlingguy.nginx, then runs `molecule test` per MOLECULE_DISTRO
```

## Commands

```bash
# Full test run (lint + converge + verify) for one platform
MOLECULE_DISTRO=centos7 molecule test

# Other platforms exercised in CI (see .travis.yml): ubuntu1604, ubuntu1404, debian9, debian8

# Iterate without tearing down the container each time
molecule converge
molecule verify

# Lint only (yamllint config: molecule/default/yaml-lint.yml; ansible-lint via the provisioner)
molecule lint
```

Molecule requires Docker. CI (`.travis.yml`) installs `molecule` and `docker` via pip and runs `molecule test` once per `MOLECULE_DISTRO` in its build matrix.

## Conventions

- `README.md` states the license as `MIT / BSD`; `meta/main.yml` says `"license (BSD, MIT)"` (an
  unedited Galaxy scaffold placeholder), while the actual `LICENSE` file is MIT-only. Confirm the
  real license before relying on any of the three.
- OS-specific behavior belongs in `vars/<Family>.yml` and `tasks/setup-<Family>.yml`, never as inline `when:` branches in shared tasks — `tasks/main.yml` only dispatches, it doesn't contain OS logic itself.
- Ubuntu runs two setup files, in order: `setup-Ubuntu.yml` (PPA) then `setup-Debian.yml` (the actual `apt` install) — `ansible_os_family` is `Debian` for Ubuntu too, so both `when:` conditions in `tasks/main.yml` match.
- `tasks/vhosts.yml` tags its `with_items` template tasks `skip_ansible_lint` deliberately — leave the tag in place when editing that file.
- `defaults/main.yml` carries two token-related variables, `nginx_tokens` and `nginx_server_tokens` — only `nginx_server_tokens` is read by `templates/nginx.conf.j2`. Treat `nginx_tokens` as unused rather than assuming it does anything.

## See also

- [README.md](README.md) — usage, full variable reference, example playbook
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to submit a change
