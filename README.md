# ansible-role-plexmediaserver

Installs and configures [Plex Media Server](https://www.plex.tv/) on Debian and Ubuntu.

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `plex_user` | `plex` | System user that runs the Plex Media Server service. |
| `plex_group` | `""` | If set, the Plex user is added to this group. Useful for granting access to media files owned by another group. |
| `plex_add_ufw_rules` | `true` | Whether to install UFW application profiles for Plex. The role does not enable or configure UFW itself — it only drops the profile files into `/etc/ufw/applications.d/`. |

See [`defaults/main.yaml`](defaults/main.yaml) for all variables.

## UFW Application Profiles

When `plex_add_ufw_rules` is `true` (the default), three UFW application profiles are installed:

- **plexmediaserver** — Standard Plex ports (32400/tcp, 3005/tcp, 5353/udp, 8324/tcp, 32410–32414/udp)
- **plexmediaserver-dlna** — DLNA-only ports (1900/udp, 32469/tcp)
- **plexmediaserver-all** — All of the above combined

These can be used with the [eirikns.ufw](https://galaxy.ansible.com/ui/standalone/roles/eirikns/ufw/) role or directly via `ufw allow plexmediaserver`.

# License

[MIT No Attribution](https://opensource.org/license/mit-0)

# Author

This Ansible role was created in 2025 by Eirik Nicolai Synnes and published as an Open Source project in 2026.

# Acknowledgements

This role uses Docker images created by Jeff Geerling for testing. The approach for developing this role, as well how to use GitHub Actions to manage it, is inspired by his work. You can find him on GitHub at https://github.com/geerlingguy.
