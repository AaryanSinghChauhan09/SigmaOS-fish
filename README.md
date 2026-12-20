# SigmaOS fish

> Forked from AaryanSinghChauhan09/SigmaOS-fish (MIT). See `SIGMAOS_FORK.md`.

## Install
```bash
# Install the package
sudo pacman -S sigmaos-fish

# Setup bash to auto-launch fish
sigmaos-setup-fish
```

## fzf.fish Keybindings
- **Ctrl+Alt+F** - Search Directory
- **Ctrl+Alt+L** - Search Git Log
- **Ctrl+Alt+S** - Search Git Status
- **Ctrl+R** - Search History
- **Ctrl+Alt+P** - Search Processes
- **Ctrl+V** - Search Variables

## Customization

To add your own functions or override sigmaos-fish functions:

```bash
# Create your own functions
mkdir -p ~/.config/fish/functions
nvim ~/.config/fish/functions/my_function.fish

# Or add to your main config
nvim ~/.config/fish/config.fish
```

User functions in `~/.config/fish/functions/` take precedence over vendor functions.

## Uninstall

```bash
sudo pacman -R sigmaos-fish
```

To restore bash, copy a backup to `~/.bashrc` (backups are saved as `.bashrc.backup-*`).
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-fish) - Full Wiki documentation for all SigmaOS components

## See Also

Related SigmaOS **sigmaos** repositories:

- [SigmaOS-aether](https://github.com/AaryanSinghChauhan09/SigmaOS-aether) — SigmaOS-aether
- [SigmaOS-aether.nvim](https://github.com/AaryanSinghChauhan09/SigmaOS-aether.nvim) — SigmaOS-aether.nvim
- [SigmaOS-amiga-screensaver](https://github.com/AaryanSinghChauhan09/SigmaOS-amiga-screensaver) — SigmaOS-amiga-screensaver
- [SigmaOS-app-env](https://github.com/AaryanSinghChauhan09/SigmaOS-app-env) — SigmaOS-app-env
- [SigmaOS-archs](https://github.com/AaryanSinghChauhan09/SigmaOS-archs) — SigmaOS-archs
