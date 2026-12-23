# SmutWorks Stash Plugins

Approved standalone Stash plugin distribution. The SmutWorks application is maintained separately.

## Stash source

Once GitHub Pages is enabled and the first packages are published, add:

```
https://thef4tdaddy.github.io/SmutWorks-StashPlugins/index.yml
```

in Stash Settings → Plugins → Available Plugins → Add Source. Only install one copy of a given plugin. Back up existing plugin configuration and state before switching sources; don't uninstall an existing plugin to migrate without checking its data directory.

The index uses versioned, checksum-verified ZIPs. Plugin-specific licenses, installation notes and credits are included with their packages. This repository initially contains no packages.

## Maintainers

Enable Settings → Pages → Build and deployment → Source → GitHub Actions. The Pages workflow deploys only `site/` from main, never the private development repository. Publication of packages is a separate, explicitly approved process.
