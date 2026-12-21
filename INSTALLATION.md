# Installation

The ComiXed Groovy Language Plugin provides the Groovy runtime required
to execute plugins written in the Groovy programming language.

## Requirements

- A running ComiXed installation.
- A ComiXed version compatible with the plugin release.

## Installing the plugin

1. Download the latest Groovy Language Plugin distribution ZIP from
   the [GitHub releases](https://github.com/comixed/comixed-plugin-language-groovy/releases)
   page.
2. Extract the distribution ZIP.
3. Locate the following JAR files:
   - `comixed-plugin-language-groovy-<version>.jar`
   - `groovy-<version>.jar`
4. Copy both JAR files into the ComiXed plugins directory.

The plugins directory is located at:

| Operating System | Directory |
| --- | --- |
| Linux | `~/.comixed/plugins` |
| macOS | `~/.comixed/plugins` |
| Windows | `%USERPROFILE%\.comixed\plugins` |

5. Restart ComiXed to load the Groovy language runtime.

## Troubleshooting

If Groovy plugins cannot be loaded:

- Verify that both JAR files are present in the plugins directory.
- Verify that the plugin version is compatible with your ComiXed installation.
- Check the ComiXed application logs for plugin loading errors.
