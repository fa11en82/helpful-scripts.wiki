Scripts and notes for setting up and looking after Ubuntu servers (tested on Ubuntu 26.04 LTS, works on 24.04).

| Tool | What it does | Manual |
|---|---|---|
| [up.sh](https://github.com/fa11en82/helpful-scripts/blob/main/up.sh) | `up`: update, upgrade and clean up all packages with one command | [up manual](Up) |
| [setup-login-screen.sh](https://github.com/fa11en82/helpful-scripts/blob/main/setup-login-screen.sh) | A fastfetch login screen with system info and a reboot-needed warning (also fixes the old neofetch one) | [login screen manual](Login-Screen) |
| [samba-share.md](Samba-Share) | Share your home folder with a Windows PC | [Samba share manual](Samba-Share) |
| [server-rebuild/](https://github.com/fa11en82/helpful-scripts/tree/main/server-rebuild) | Snapshot your servers' setup, rebuild any of them step by step, keep secrets in an encrypted vault and archive (primary + alternates), and health-check them with suggestions | [server-rebuild](Server-Rebuild) (one manual per tool) |

## New server: in this order

1. [up](Up): update everything first.
2. [Login screen](Login-Screen).
3. (Optional) [Samba share](Samba-Share).
4. (Recommended) Add it to [server-rebuild](Server-Rebuild) so you can rebuild it if it ever dies.

Each manual covers what you need, setup, every option, what it changes, troubleshooting and how to remove it.

**All commands on one page:** [COMMANDS.md](Commands).

## Questions and feedback

Found a bug or have an idea? [Open an issue](https://github.com/fa11en82/helpful-scripts/issues). For questions, or just to say hi, come to [#repo-chat](https://discord.gg/bEDxMuupYX) on my Discord server,
or message me there: [fa11en82](https://discord.com/users/495083764758872064).

## License

MIT. See [LICENSE](https://github.com/fa11en82/helpful-scripts/blob/main/LICENSE).
