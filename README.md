# Ciranda's Homebrew tap

Casks for [Ciranda](https://ciranda.dev)'s apps.

## Myna

[Myna](https://myna.ciranda.dev) posts a video once and sends it to all your social networks.

```sh
brew trust --cask ciranda-dev/tap/myna
brew install --cask ciranda-dev/tap/myna
```

Homebrew loads a cask from a tap other than its own only once you trust it. The cask installs `Myna.app` and the
`myna` command for agents. Update with `brew upgrade --cask myna`, remove with `brew uninstall --cask myna`
(`--zap` also removes Myna's data).

## License

AGPL-3.0-only, like [Myna](https://github.com/ciranda-dev/myna) itself.
