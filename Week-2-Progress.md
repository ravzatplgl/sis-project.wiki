## Week 2 Progress

- Added status.sh to show container, network, volume and database state
- Added reset.sh to remove containers, network and the database volume
- Made the Postgres image tag and Docker Hub username configurable via .env
- Added push.sh and pushed the first image (v0.1, latest) to Docker Hub
- Verified the Docker Hub repository is publicly accessible
- Updated the README with all scripts and the docker pull command
- Verified start.sh, stop.sh and reset.sh are idempotent and shellcheck clean

Next week: libpqxx database layer, CRUD commands, tests, CI, documentation.