# Office Nameplate Generator

## Checks and deploys

This repo does not use GitHub Actions for tests or deploys. Before merging, rebase on
origin/main, run `scripts/check`, and put the commit it passed on in the pull request
description. After merging, check out the new main and run `scripts/deploy`. Merging alone
deploys nothing.

Both scripts need Docker with buildx. In an Amp orb, install and start it first:
`sudo apt-get update && sudo apt-get install -y docker-buildx-plugin && sudo systemctl start docker`.
`scripts/deploy` pushes to ghcr.io with the `GHCR_TOKEN` secret, or with an earlier
`docker login ghcr.io`.
