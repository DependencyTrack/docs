# Supported versions

Dependency-Track supports the latest minor release line. For example, while 5.3.0 is in development, `5.2.x` receives fixes as patch releases.

## Support phases

When a new minor version reaches general availability (GA), the previous line receives security fixes only for 4 weeks. After that, it receives no further releases.

The release of 5.3.0 shows how this works:

| Period | `5.3.x` | `5.2.x` |
|:-------|:--------|:--------|
| Before the 5.3.0 release | In development | Bug fixes and security fixes |
| First 4 weeks after 5.3.0 | Bug fixes and security fixes | Security fixes only |
| Later | Bug fixes and security fixes | Unsupported |

Patch releases don't include every bug fix. Fixes that need new features or breaking changes ship only in the next minor version.

## Patch releases

Fixes ship only as new patch releases of a supported line. A fix in `5.2.4` reaches you only once you upgrade to `5.2.4` or later. Maintainers don't publish fixes for older patch releases.

Upgrade to the latest patch release of your minor version to receive all fixes. To find it, see the [API server releases](https://github.com/DependencyTrack/dependency-track/releases) and the [frontend releases](https://github.com/DependencyTrack/frontend/releases). Before you upgrade to a new minor version, read the [upgrade guides](../guides/upgrading/index.md).

## Major versions

Dependency-Track v4 reached end of life in December 2026. It no longer receives updates, including security fixes. To move to v5, see [Migrating from v4](../guides/administration/migrating-from-v4.md).

## Reporting vulnerabilities

To report a vulnerability, follow the [security policy](https://github.com/DependencyTrack/.github/blob/main/SECURITY.md).
