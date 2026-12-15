<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/getkeystile/keystile/main/docs/brand/header-dark.png">
    <img src="https://raw.githubusercontent.com/getkeystile/keystile/main/docs/brand/header-light.png" alt="keystile: credential proxy for AI agents" width="640">
  </picture>
</p>

keystile is a credential-brokering proxy for AI agents, written in OCaml.
The agent holds only a short-lived session token: keystile adds the
credentials on the way to the API, so the agent never has them.

- [keystile](https://github.com/getkeystile/keystile): the server, the CLI and the Web UI
- [terraform-provider-keystile](https://github.com/getkeystile/terraform-provider-keystile): the Terraform and OpenTofu provider
- [homebrew-tap](https://github.com/getkeystile/homebrew-tap): `brew install getkeystile/tap/keystile`
