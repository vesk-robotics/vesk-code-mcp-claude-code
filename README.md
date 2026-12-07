# Vesk Code MCP for Claude Code

Connect Claude Code to Vesk to browse ROS 2 checks and review evidence from your Vesk Hosted runs. Sign in with a Vesk account that has Hosted access.

## Connect

After installing the plugin, open `/mcp` in Claude Code, select the Vesk server provided by the plugin, and follow the browser sign-in. The plugin uses Vesk’s registered public Claude Code client and the same callback port (8080) as the manual installation.

For a read-only first request, ask Claude to use `describe_ros_checks` to list the available checks. Starting a Hosted run is a separate action that can consume credits.

[Manual installation](https://www.vesk.app/#install) · [Support](https://www.vesk.app/support) · [Privacy](https://www.vesk.app/privacy) · [Terms](https://www.vesk.app/terms)

## License

The three setup files are covered by the [MIT License](LICENSE).
