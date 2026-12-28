# dotfiles

A set of hidden plain-text configuration files.

## Setup

This setup targets Apple silicon macOS and expects
[Homebrew](https://brew.sh/) at `/opt/homebrew`. Run setup from the repository
root:

```sh
script/setup
```

Setup preflights every managed destination before making changes, accepts
existing links that resolve to the intended sources, and never replaces a
conflict. If preflight fails, it makes no changes. A later filesystem or
Homebrew failure may leave safe partial progress; resolve the failure and
rerun setup.

Store the machine's Git author identity outside the repository:

```sh
git config --file "$HOME/.gitconfig.local" user.name "Your Name"
git config --file "$HOME/.gitconfig.local" user.email "you@example.com"
chmod 600 "$HOME/.gitconfig.local"
```

## Validation

Run this repository check before committing changes:

```sh
script/check
```

Checks setup behavior, repository and staged whitespace, sensitive filenames,
final newlines, [zsh](https://github.com/zsh-users/zsh) syntax and environment,
and macOS ignore patterns. [Gitleaks](https://github.com/gitleaks/gitleaks)
scans working files, staged content, and Git history for secrets.

After completing the manual setup below, audit the local machine with:

```sh
script/doctor
```

Pass `--network` to also verify GitHub SSH authentication and repository
access:

```sh
script/doctor --network
```

The doctor is read-only. UI-only checks are reported and require separate verification.

## [Homebrew](https://brew.sh/)

Setup installs missing formulae and casks using `brew bundle --no-upgrade`,
skipping upgrades of already-installed Brewfile entries. Installing missing
packages may still update required dependencies. See the
[Homebrew Bundle documentation](https://docs.brew.sh/Brew-Bundle-and-Brewfile).

After completion:

- In Tailscale, add its command-line integration from Settings. This installs
`/usr/local/bin/tailscale`; no shell configuration is required. Keep Tailscale
SSH disabled.
- Before signing in to Codex, add `cli_auth_credentials_store = "keyring"` at
the top level of `~/.codex/config.toml`. This keeps credentials in Keychain and
`~/.codex/auth.json` absent.

For routine maintenance, audit the machine and refresh Homebrew metadata:

```sh
script/doctor && brew update
```

Run `brew upgrade` separately when ready to install available updates.

## [1Password](https://1password.com/)

### CLI

Access 1Password from the terminal to load secrets, manage items, and more.

Enable `Settings > Developer > Integrate with 1Password CLI`.

### SSH Agent

1Password manages two separate Ed25519 keys for Git. Both private keys stay
in 1Password. The SSH agent authenticates GitHub connections, and
`op-ssh-sign` signs Git commits.

#### Authentication Key

For GitHub SSH access, follow
[1Password's SSH guide](https://www.1password.dev/ssh/get-started):

- Generate an Ed25519 key named `Authentication Key` in the Private vault and
  register it with GitHub as an authentication key whose title is the output
  of `scutil --get ComputerName`.
- Download its public key to `~/.ssh/op_authentication.pub` and enable the
  1Password SSH Agent. Display key names in authorization prompts.
- Decline 1Password's automatic SSH configuration edit, which targets
  `Host *`, and configure only GitHub to use the agent:

```sshconfig
Host github.com
  HostName github.com
  User git
  IdentityAgent "~/Library/Group Containers/2BUA8C4S2C.com.1password/t/agent.sock"
  IdentityFile ~/.ssh/op_authentication.pub
  IdentitiesOnly yes
```

Normalize the local SSH permissions expected by `script/doctor`:

```sh
chmod 700 "$HOME/.ssh"
chmod 600 "$HOME/.ssh/config"
chmod 644 "$HOME/.ssh/op_authentication.pub"
```

The local identity file is only the public-key selector described in
[1Password's advanced SSH configuration](https://www.1password.dev/ssh/agent/advanced).
Verify the setup with:

```sh
ssh -T git@github.com
git ls-remote origin HEAD
```

When prompted, authorize the requesting app with Touch ID and leave approval
for all applications disabled. If you use 1Password's SSH bookmarks, select
Terminal under `Settings > Developer > Advanced > Open SSH URLs with`.

After removing obsolete local private keys, enable
`Settings > Developer > Watchtower > SSH keys`.

#### Signing Key

Use a separate Ed25519 key in 1Password and register its public key with
GitHub as a signing key. Follow [1Password's signing guide](https://developer.1password.com/docs/ssh/git-commit-signing/)
and put the Git settings in `~/.gitconfig.local`. Set `user.signingkey` to the
inline public key, `commit.gpgsign` to `true`, `gpg.format` to `ssh`, and
`gpg.ssh.program` to `/Applications/1Password.app/Contents/MacOS/op-ssh-sign`.

`script/doctor` checks the global Git defaults, signer executable and distinct
public keys. It doesn't sign anything or verify GitHub signing key registration.

## [Rex](https://www.superlogical.com/rex)

`script/setup` installs Rex on the Mac through the
[`rex-app` Homebrew cask](https://formulae.brew.sh/cask/rex-app).

### SSH

Rex [recommends SSH](https://www.superlogical.com/rex/docs/linux/remote-access#ssh)
as the starting point for remote access. Use the Mac's existing Tailscale
hostname and macOS Remote Login, not Tailscale SSH. This does not require
Rex's built-in Tailscale serving or HTTPS certificates. In
`System Settings > General > Sharing > Remote Login`, set `Allow access for`
to `Only these users` and list only your Mac account. Connecting over
Tailscale does not restrict Remote Login to the tailnet; use firewall rules
if inbound SSH must be tailnet-only.

Rex looks for its CLI on the non-interactive SSH shell's `PATH`, at
`~/.local/bin/rex`, or in the installed macOS Rex Server. The `PATH` inside
a local Rex pane can differ from the SSH shell's. If remote access already
works, no extra link is needed. If Rex cannot find the CLI over SSH,
add a fallback link from a local Rex pane:

```zsh
rex_cli=$(whence -p rex)
if [[ -f "$rex_cli" && -x "$rex_cli" ]]; then
  mkdir -p "$HOME/.local/bin" &&
    ln -s "$rex_cli" "$HOME/.local/bin/rex"
fi
```

`script/doctor` checks these locations locally without opening an SSH
connection.

### iOS

Install [Rex on iPhone](https://apps.apple.com/us/app/rex-by-superlogical/id6813649254)
from the App Store and connect both devices to the same tailnet.

Create a key under
[`Settings > Remote Hosts > SSH Key`](https://www.superlogical.com/rex/docs/reference/ios-settings#remote-hosts).
Add only its public key to the Mac's `~/.ssh/authorized_keys` (mode `600`).

Add `ssh://<mac-user>@<mac-tailnet-hostname>` as a remote host and verify the
Mac's SSH host key on first connection. Keys and the machine's tailnet
hostname stay outside the repository. Leave `Forwards` empty unless you
need to reach a separate service on the Mac.

## Notes

- Native Zsh is used without a shell framework. `.zprofile` defines the login
environment and a unique `PATH`; `.zshrc` provides completion, history,
[mise](https://github.com/jdx/mise), and a prompt with Git and exit status.
- Git uses the shared macOS ignore file, `master` as the initial branch, and
the shell's default editor (`nano`, set in `.zprofile`).
- `.editorconfig` defines the repository's editing conventions, while
`.gitattributes` tells Git to normalize text to LF. `.gitignore` is exempt
because its macOS filename patterns contain intentional carriage returns.
- [Google Chrome](https://formulae.brew.sh/cask/google-chrome) is installed
through [Homebrew](https://brew.sh/); profiles and browser data remain outside
this repository.
- [Little Snitch 6](https://formulae.brew.sh/cask/little-snitch@6) is
installed through [Homebrew](https://brew.sh); its rules, traffic history,
license, and network-extension approval remain outside this repository.
- [Rex](https://www.superlogical.com/rex) is the default terminal, installed
through Homebrew as `rex-app`. We use its built-in defaults and keep app
settings and session state outside this repository.
- [SuperDuper!](https://www.shirt-pocket.com/superduper4.php) is installed
through Homebrew. Register it and grant Full Disk Access and Background
Activity on each Mac, then configure and test backup jobs in the app. Backup
destinations, schedules, licenses, and recovery keys stay outside this
repository.
- [Tailscale](https://formulae.brew.sh/cask/tailscale-app) is installed through
[Homebrew](https://brew.sh/) using its standalone macOS app; authentication and
tailnet configuration remain outside this repository.
- Credentials are managed via [1Password](https://1password.com/) and remain
outside this repository.
