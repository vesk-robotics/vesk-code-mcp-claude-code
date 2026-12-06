# Vesk Code MCP for Claude Code

This private plugin candidate connects Claude Code to Vesk over Streamable HTTP. Use your Vesk account to browse ROS 2 checks and review run evidence you can access.

## Connect

After installing the plugin, open `/mcp` in Claude Code, select the Vesk server provided by the plugin, and follow the browser sign-in. The plugin uses Vesk’s registered public Claude Code client and the same callback port (8080) as the manual installation.

For a read-only first request, ask Claude to use `describe_ros_checks` to list the available checks. Starting a Hosted run is a separate action that can consume credits. If you already have a manual Vesk connection, leave it configured when testing the plugin.

[Manual installation](https://www.vesk.app/#install) · [Support](https://www.vesk.app/support) · [Privacy](https://www.vesk.app/privacy) · [Terms](https://www.vesk.app/terms)

## License

The three setup files are covered by the [MIT License](LICENSE).
