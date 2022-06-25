### List of samples:
- [Script to build EVMOS chains and run with docker compose](https://github.com/VictorTrustyDev/EVMOS-sample-scripts/blob/main/blockchain-in-docker)
- [Script to build & setup Hermes as an IBC relayer](https://github.com/VictorTrustyDev/EVMOS-sample-scripts/blob/main/hermes-as-ibc-relayer)
- [Script to setup Big Dipper (backend bdjuno with hasura as graphql service & frontend Big Dipper 2.0 for Cosmos based chains)](https://github.com/VictorTrustyDev/EVMOS-sample-scripts/blob/main/big-dipper-as-block-explorer)

[This docs](https://github.com/VictorTrustyDev/EVMOS-sample-scripts/blob/main/Install-Required-Tools-on-Ubuntu.md) guide you how to setup all required tools used by the repo on an Ubuntu machine (I use 22.04 LTS)

`(Not recommended) Tips:` There is script named [all-in-one.sh](https://github.com/VictorTrustyDev/EVMOS-sample-scripts/blob/main/all-in-one.sh), if you are using an OS which supports `systemd` and some required tools, you can create everything just by running this script (EVMOS x2 + Big Dipper x2 + Hermes)