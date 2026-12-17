# RStudio Server connectivity in Codespaces

This repository holds dev container configurations
for launching RStudio Server in Codespaces
to demonstrate a connectivity issue.

Both install RStudio Server from a recent version,
with a stock Microsoft `devcontainers` Docker image.

There are two configurations:

* `broken`; installing the server alone
* `fixed`; adding the Caddy reverse proxy with minimal configuration
   to solve the problem
   * :warning: This configuration is deliberately minimal to illustrate the issue.
     There may be more hardening possible.

Creating a codespace takes a minute or two.

When you can make a connection via `curl localhost:8787`,
then everything should be ready.

## Selecting a dev container configuration for Codespaces

Follow [GitHub's documentation](https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository).

You will need to select "New with options" when creating a codespace,
and then select the appropriate dev container configuration,
which is either of:

* `RStudio Server (broken Codespaces connectivity)`
* `RStudio Server (fixed Codespaces connectivity)`

## Use of LLMs

LLMs were used with a chat interface to help diagnose the problem,
and write the configurations here.

However, I have edited, reviewed, and tested the configurations manually.
