<img src="plugins/swell/assets/logo.png" alt="Swell" width="88" height="88">

# Swell for ChatGPT and Claude

Look up your last workout, see what you lifted and draft a Plan to review and save in Swell. Swell connects to the account you use on iPhone. Training notes, meals and Apple Health readings stay on your phone.

[Copy the install prompt](https://swellapp.app/connect) · [Connect by hand](https://swellapp.app/support#chat-apps) · [Download the plugin](https://github.com/rishirsv/swell-plugin/releases/latest/download/swell.zip)

## Install in Claude Code

Run these commands, then reopen Claude Code and use `/mcp` to sign in with Apple.

```sh
claude plugin marketplace add rishirsv/swell-plugin
claude plugin install swell@swell-labs
```

## Use in ChatGPT or Claude

Add the hosted server at `https://swellapp.app/api/mcp` as a custom connector and choose OAuth. Leave the client credentials blank for dynamic registration. Follow the [client instructions](https://swellapp.app/support#chat-apps) for the approval steps. A workspace administrator may need to enable custom connectors.

Try “What did I lift in my last workout?” or “Draft a three-day Plan using dumbbells and a bench.”

## License and artwork

The MIT license in the plugin directory covers its code, skills and documentation. The Swell name and icon belong to Swell Labs. You may redistribute the included icon with this plugin and use it to identify Swell in a client or directory. Swell Labs retains the rights to the artwork, hosted service and iPhone app.

[Privacy](https://swellapp.app/privacy) · [Terms](https://swellapp.app/terms) · [Support](https://swellapp.app/support)
