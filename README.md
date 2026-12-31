# Prism Launcher Cracked Flatpak Repository

This is the repository used to publish builds of the [Diegiwg's launcher fork](https://github.com/Diegiwg/PrismLauncher-Cracked) to my own Flatpak remote at `https://prism.tenkuma.org`.

## Usage

Our repository can be added through its `.flatpakrepo` in most software centers using [this link](https://prism.tenkuma.org/prismlauncher.flatpakrepo). It should appear in search!

You can also start using it through the CLI:

```bash
$ flatpak remote-add --if-not-exists prismlauncher https://prism.tenkuma.org/prismlauncher.flatpakrepo
$ flatpak install org.tenkuma.PrismLauncher
```

## Special Thanks

- [Official PrismLauncher flatpak repo](https://github.com/PrismLauncher/flatpak)
- [Diegiwg's PrismLauncher fork that enables offline account](https://github.com/Diegiwg/PrismLauncher-Cracked)
- [Flatpak's official documentation](https://docs.flatpak.org/en/latest/hosting-a-repository.html)
- [proletarius101's](https://gitlab.com/proletarius101) [GitLab CI template](https://gitlab.com/accessable-net/gitlab-ci-templates)
