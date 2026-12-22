# Contributing

Read [features/status](FEATURES.md), the [roadmap](ROADMAP.md), the [project scope](docs/SCOPE.md),
[hardware boundaries](docs/HARDWARE.md) and the [code of conduct](CODE_OF_CONDUCT.md). Use the
bug or feature issue template to propose focused work. Release maintainers should follow
[the release guide](docs/RELEASING.md); a green build is not permission to publish a
stable or hardware-supported release.

Start with a focused issue and a small branch. Describe the behavior changed, affected
runtime components, verification, and remaining risks. Preserve unrelated work and
distinguish unit tests from fresh-install proof. Issues and pull requests are read
best-effort by one maintainer with no promised response time, the same no-SLA terms as
[SECURITY.md](SECURITY.md). Report security problems as it says, never in a public issue.

## Finding work

Discussions and blank issues are disabled for the source-first launch. Use the
bug/install/feature templates for focused reports and proposals; discuss an
existing task in its issue. This keeps one searchable queue for a single
maintainer. Security reports still use the private routes in SECURITY.md.
These launch defaults can be revisited through a feature proposal.

Read the [contributor map](docs/CONTRIBUTOR-MAP.md) to find the actual runtime,
tests and build entry points without learning the old milestone numbering.

The pinned [Start here issue](https://github.com/Solvely-Colin/ClawOS/issues/86)
collects newcomer entry points and source-only launch expectations.

Small starter tasks: [plain-language glossary #89](https://github.com/Solvely-Colin/ClawOS/issues/89),
[keyboard reference #90](https://github.com/Solvely-Colin/ClawOS/issues/90), and
[offline documentation-link check #91](https://github.com/Solvely-Colin/ClawOS/issues/91).
Check whether a task is still open and comment before starting to avoid overlap.

Issues carry labels. `good first issue` and `help wanted` mark work open to newcomers.
Docs, CI (`ci`) and unit-tested modules need no VM; CI checks them on every pull request.
Installer, boot and fresh-install work (`installer`, `hardware`, `evidence`) is labeled
`needs-vm` and needs a disposable Arch VM with a blank disk. The separate visual
prototype must be ported and tested before it becomes runtime behavior.

## Environment

- Build ISOs and run install and boot tests in a disposable Arch VM.
- Use your own provider credentials through OpenClaw setup. Never commit auth
  databases, browser profiles, tokens, keys, VM disks, firmware variables,
  checkpoints, credential screenshots or personal transcripts.
- Review privileged scripts before execution. Installer/recovery experiments
  belong on disposable disks with an independent recovery route.

## Testing without Arch or KVM

`.github/workflows/ci.yml` runs four jobs on every push and pull request. None
needs provider keys, KVM or an ISO build, so a PR gets checked with no local
Arch install; a green run is source evidence only:

- `unit-tests` (ubuntu-latest): the m1 and m3 Python unit tests, the OpenClaw
  plugin Node tests and `git diff --check`.
- `arch-preflight` (`archlinux:base-devel` container): `./image/bin/preflight-iso`,
  the same Arch source gate `tools/ci/build-release.sh` runs before an ISO build,
  followed by the D-Bus caller-boundary proof from `services/clawosd/README.md`, which runs as
  root against a private bus with real UIDs.

- `container-wrapper` exercises the contributor container entry point and D-Bus proof.
- `prototype` installs/builds the frozen visual prototype, runs its retained Sites
  tests, and checks dev/production rendering and Fast Refresh in Chromium. See
  [its README](experiments/shell-prototype/README.md) for local commands and limitations.

To check active documentation in a Python 3.12 virtual environment, run:

```sh
python3 -m pip install --only-binary=:all: --no-deps --require-hashes -r tools/requirements-docs.txt
python3 -m unittest discover -s tools -p test_doc_links.py
python3 tools/check_doc_links.py
```

Stage new linked files first. The check uses tracked paths and skips external
URLs, heading fragments, historical docs and frozen experiment records.

Local equivalents:

- The complete unit suite runs on Linux with Python 3.12+ and Node 24+
  (commands in the README). Some tests require `fcntl`, POSIX file operations
  and Linux paths; on Windows or macOS use the Linux container instead.
- The source gate runs on any Docker host with the ci.yml recipe (CI also pins
  the Arch snapshot from `image/config/versions.env`; the recipe covers the source
  gate only, not the D-Bus proof):

  ```sh
  docker run --rm -v "$PWD:/src" -w /src archlinux:base-devel bash -c \
    'pacman -Syu --noconfirm git inetutils nodejs python jq shellcheck &&
     git config --global --add safe.directory /src && ./image/bin/preflight-iso'
  ```

- `./image/bin/run-qemu --software` boots a built ISO under QEMU's TCG emulator
  without KVM; slow, but it works where hardware virtualization is unavailable.
- `image/tests/boot-smoke-qemu`, `image/tests/m2-e2e-qemu` and `image/bin/run-installer-qemu`
  currently require KVM.
- Windows hosts drive an already-provisioned QEMU (WHPX) VM with the scripts in
  [tools/windows/README.md](tools/windows/README.md); they are not an installer.

## Running the source gate without Arch

`./image/bin/preflight-iso` needs an Arch userland. On any host with Docker or
Podman (Debian, Fedora, macOS, Windows with Git Bash), run it in the same
`archlinux:base-devel` container CI uses:

```sh
tools/dev/preflight-in-container.sh
```

The script pins the Arch package archive to `ARCH_SNAPSHOT` from
`image/config/versions.env`, installs the same packages, mounts the checkout
read-only at `/src`, runs `./image/bin/preflight-iso` and exits with its status.
`--dbus` also runs the D-Bus caller-boundary proof from `services/clawosd/README.md`;
`--help` lists the rest. Run it from a normal clone, not a linked worktree.
The recipe is the `arch-preflight` job in `.github/workflows/ci.yml`; change
both together. Boot and install tests still need a disposable Arch VM.

## Before submitting

Follow [document ownership](docs/DOCUMENTATION.md): public guides and redacted
evidence belong in Git; operator handoffs, launch diaries, prompts and private
demo notes belong in ignored local storage. Removal from the current tree does
not erase Git history.

The shared `.gitignore` excludes local agent worktrees, private transfer data,
VM state, credentials and generated caches. Keep those rules in the repository,
not only in `.git/info/exclude`. `image/tests/test_gitignore.py` checks them in an
isolated Git repository and rejects tracked files hidden by the shared rules.
Ignore rules do not untrack existing files or remove past commits. Source,
fixtures, artwork and frozen prototypes need deliberate migration/removal,
not an ignore rule that conceals edits.

1. Run focused tests and `./image/bin/preflight-iso` for OS integration, in Arch
   or through `tools/dev/preflight-in-container.sh`.
2. Include the source revision and execution environment. Deployment evidence
   should include job ID, terminal receipt, checkpoint and file drift.
3. Verify UI changes visually and with keyboard navigation; follow Carapace
   and preserve focus/return behavior, not just colors.
4. Review the staged diff for generated or personal files. Secret-scan source
   and history before sharing a new baseline.

## License and merging

After the [public baseline reset](docs/HISTORY.md), start from a fresh clone.
Do not merge an archived pre-reset branch into current history. Reapply reviewed
changes on a new branch; the one-time reset does not waive normal PR checks.

Contributions are accepted under the [MIT License](LICENSE): inbound terms equal outbound
terms, and there is no CLA. Do not submit code you cannot license that way. Third-party
material (copied files, snippets, artwork, fonts) must be listed in [NOTICE.md](NOTICE.md)
with its origin and license. Pull requests are merged with merge commits, as #1-#3 were;
that is the owner decision in #13. The active main ruleset permits merge commits
only, requires a PR and the four checks `unit-tests`, `arch-preflight`,
`container-wrapper`, and `prototype`, and blocks force-push and deletion.
Zero approvals are required; CODEOWNERS is informational. Administrators retain
bypass for recovery, not the normal contribution path; explain any use in the PR.
The `v*` tag ruleset restricts creation, update and deletion to administrators.

Since the 2026-09-10 public launch, Actions requires full-commit-SHA action pins
and permits only GitHub-owned or verified-creator actions. An unpinned action is
blocked even when GitHub owns it; a pinned action from an unapproved creator is
also blocked. Reusable workflows may use tags. All external contributors need
workflow-run approval. Workflow tokens default to read-only and cannot approve
PR reviews. These settings protect the repository workflow, not the guest OS.

## Safety and boundaries

- Routine reversible work may proceed within the task. Ask before destructive
  actions, even when root access exists. Checkpoint before risky changes.
- Runtime rollback covers managed files, not root/home/boot or external services
  as a single transaction. Full Root is not an untrusted-agent sandbox.
- Never hard-stop QEMU in normal operation; use guest shutdown or ACPI. Forced
  recovery termination needs explicit approval.
- OpenClaw owns conversations, model selection and credentials. Do not create
  a second provider catalog or independent transcript store.
- Build on the pinned Arch base and ClawOS-owned integration. Do not introduce
  another distribution's wrappers, repositories, themes or runtime dependencies.
  Keep regression checks that enforce this boundary.
- Delivery uses an OpenClaw 2026.8.2 adapter. Dependency changes require adapter
  and end-to-end verification, not removal of its version guard.
