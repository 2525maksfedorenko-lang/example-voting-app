## Assessment: vote image smoke check (pull-request CI)

**What it verifies.** `.github/workflows/vote-smoke.yml` runs one job, *vote image serves HTTP 200*, on every pull request (opened, synchronize, reopened). It:

1. builds the default (final) stage of `./vote/Dockerfile` with `./vote` as context, from the PR's code (the PR merge ref);
2. starts a container from that image with port 80 published to `127.0.0.1:8080`;
3. polls `GET /` every 2 s for up to 60 s and passes **only** on HTTP 200. A connection error or any other status keeps retrying until the deadline, then fails. If the container exits first, the check fails immediately;
4. always prints `docker inspect` status and the container logs, uploads them as the `vote-container-logs` artifact on failure, then removes the container.

**Green** means the image the PR would produce starts and serves its root page. **Red** means the build failed, the process died, or `/` did not answer 200 within 60 s. The failing step names the reason; logs are in *Show container logs*. The run summary shows the tested commit, the HTTP status and the time to ready.

Safety: `permissions: contents: read`, `pull_request` trigger (not `pull_request_target`), no secrets, the image is loaded locally and never pushed, no external infrastructure is touched. Third-party actions are pinned to commit SHAs. The only cache used is the GitHub Actions build cache, which needs no extra permissions.

**How to rerun.** In GitHub: open the PR > *Checks* > *Vote image smoke test* > *Re-run jobs*, or push a commit to the PR branch. Locally (Docker only):

```bash
docker build -t vote-smoke ./vote
docker run -d --name vote-smoke -p 127.0.0.1:8080:80 vote-smoke
for i in $(seq 30); do [ "$(curl -s -o /dev/null -w '%{http_code}' --max-time 5 http://127.0.0.1:8080/)" = 200 ] && echo PASS && break; sleep 2; done
docker logs vote-smoke; docker rm -f vote-smoke
```

**Limitation.** The check proves only that the vote web process starts and renders `/`. It does not cast a vote, so Redis connectivity and the rest of the stack (worker, db, result) are not tested: a bug in the POST path or a wrong Redis hostname would still pass. Also, `vote/requirements.txt` is unpinned, so the same commit can build with different library versions on different days.

**Tested commit and tool versions.**

- Baseline: `63e9150ca17af4ed05880d4245e486481f73fcb4`; branch `assessment-ci`
- Tested commit: `da83254763b3c75859b6e867a69d9f3a981d4222` (workflow + README), green run: https://github.com/2525maksfedorenko-lang/example-voting-app/actions/runs/49366838777 (HTTP 200 after 2s); the README-only commit after it gets its own run on the same PR
- Pull request: https://github.com/2525maksfedorenko-lang/example-voting-app/pull/1
- CI tools: GitHub-hosted runner `ubuntu-24.04` (image 20261129.29.1), Docker Engine 28.0.4, Buildx v0.39.1, Compose v2.38.2
- Local verification before pushing: Docker Engine 29.9.0 (WSL2): 3/3 clean builds passed (HTTP 200 in under1 s). Two deliberately broken images (not committed) were also run against the same wait script: a process that exits at startup failed immediately with its logs, and a server listening on the wrong port failed at the deadline with `last status: 000`
- Actions: `actions/checkout` v7.0.1, `docker/setup-buildx-action` v4.4.1, `docker/build-push-action` v7.4.0, `actions/upload-artifact` v7.0.2

No application files were changed.

Done by Maks Fedorenko. Total time from starting the task to a green PR check: about 11 minutes.

---

# Example Voting App

A simple distributed application running across multiple Docker containers.

## Getting started

Download [Docker Desktop](https://www.docker.com/products/docker-desktop) for Mac or Windows. [Docker Compose](https://docs.docker.com/compose) will be automatically installed. On Linux, make sure you have the latest version of [Compose](https://docs.docker.com/compose/install/).

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

Run in this directory to build and run the app:

```shell
docker compose up
```

The `vote` app will be running at [http://localhost:8080](http://localhost:8080), and the `results` will be at [http://localhost:8081](http://localhost:8081).

Alternately, if you want to run it on a [Docker Swarm](https://docs.docker.com/engine/swarm/), first make sure you have a swarm. If you don't, run:

```shell
docker swarm init
```

Once you have your swarm, in this directory run:

```shell
docker stack deploy --compose-file docker-stack.yml vote
```

## Run the app in Kubernetes

The folder k8s-specifications contains the YAML specifications of the Voting App's services.

Run the following command to create the deployments and services. Note it will create these resources in your current namespace (`default` if you haven't changed it.)

```shell
kubectl create -f k8s-specifications/
```

The `vote` web app is then available on port 31000 on each host of the cluster, the `result` web app is available on port 31001.

To remove them, run:

```shell
kubectl delete -f k8s-specifications/
```

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them in Docker at a basic level.
