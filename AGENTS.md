# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md



## Repository-specific

### Purpose

This formula installs the Trellix Agent (formerly McAfee Agent) for use with an ePO server. The only state is `trellix-agent`. Its `init.sls` includes `.windows` when the `os_family` grain is `Windows` and `.elx` otherwise. On Linux, the state installs `unzip` and `ed`, optionally opens firewalld for the agent ports, stages the ePO-exported `install.sh` from `source` (checked with `source_hash`), purges the packages in `rpms`, and runs `sh /root/install.sh <installer_opts>`. On Windows, the state installs the winrepo package named by `package` (and `version`, if set) with `pkg.installed`. Settings come from the `trellix-agent:lookup` pillar. Linux keys are `source`, `source_hash`, `client_in_ports`, `client_in_sources`, `installer_opts`, and `rpms`. Windows keys are `package` and `version`. CI tests on AlmaLinux 8 and 9 and on `windows-2019` and `windows-2022`.

### Formula-specific files

- `trellix-agent/elx/map.jinja` and `trellix-agent/windows/map.jinja`: each OS directory has its own `map.jinja`. It sets defaults in `load_yaml` and merges them with `salt['pillar.get']('trellix-agent:lookup', merge=True)`.
- `trellix-agent/elx/install.md`: manual installation steps. No state includes it.

### Deviations from the salt-formula profile

- There is no `libmapstack.jinja` or `parameters/` directory. Each OS directory has its own `map.jinja` that reads only the `trellix-agent:lookup` pillar. The profile's Parameters section does not apply.
- `tests/pillar/test-linux-main` is the pillar for both the Linux and the Windows test jobs.
