# arch-mirrorlist

Auto-synced mirror of the Arch Linux [`pacman-mirrorlist`](https://gitlab.archlinux.org/archlinux/packaging/packages/pacman-mirrorlist).

A daily GitHub Action fetches the upstream `mirrorlist` and extracts the mirror
domains into `mirrorlist-domains.txt`:

```sh
cat mirrorlist | cut -d "/" -f 3 | grep -v "#" | grep -v '^$' > mirrorlist-domains.txt
```

## Files

- `mirrorlist` - synced copy of the upstream file
- `mirrorlist-domains.txt` - extracted mirror domains, one per line

The sync runs daily at 06:00 UTC and can also be triggered manually from the
Actions tab.
