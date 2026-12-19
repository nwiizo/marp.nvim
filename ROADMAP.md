# Explain why a deck previews differently on two machines

When the same Markdown exports differently, the presenter needs to identify
the plugin, renderer and project configuration in use before changing a deck.

## v2.1.0

`:checkhealth marp` reports the editor plugin version separately from Marp CLI.
The plugin identifier should survive a missing renderer. Run the existing
headless export and temporary-server tests to guard the preview lifecycle.

## Next

Show the resolved configuration path and working directory for the current
buffer. Check two projects with different configuration files in one editor.
Keep local file access opt-in. A diagnostic must never start a preview server.
