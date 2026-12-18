# Running the DSE Controller via Docker Compose

Use this example to run the DSE Controller using Docker Compose.

## Parameters

By default, Docker Compose will read parameters like DSE version, server name, ports and path to storage from an environment file `.env`. Read [Configure](configure.md) section on how to create and modify the `.env` file.

To use the commands below, you must in the `aidc` directory, where the Docker Compose files are located:

```bash
cd ${REPODIR}/aidc
```

## Starting

To start the controller, use

```bash
docker compose up -d
```

From release 26.2, `compose.yml` starts two containers: the DSE Controller and the Ingress Controller in front of it. Load both images first (see [Controller Installation](controller.md)). The Ingress Controller serves the web UI and gRPC over TLS on the `WEBUI` port (443). The DSE Controller also publishes its insecure gRPC port on `GRPC` (50001), for clients that fall back from TLS and for the OTG API. You need Docker Compose 2.17 or later.

To run a release before 26.2 (`env.2.2.5` to `env.2.22.8`), use the single-container file `compose.v2.yml`, for example `docker compose -f compose.v2.yml up -d`.

To display logs, use

```bash
docker compose logs -f
```

## Stopping

To stop the controller, use

```bash
docker compose down
```

## IxNetwork off chassis

Trials with 32 or more ranks need IxNetwork installed off chassis. To use it, uncomment and set the IP address of the IxNetwork API server in `.env`, and the REST port if it is not 11009:

```bash
IXNETWORK_API_SERVER=<ipaddress>
IXNETWORK_REST_PORT=11009
```

Then start the controller as usual with `docker compose up -d`. `compose.yml` passes them to the DSE container as `IXNETWORK_API_SERVER` and `restport`. When `IXNETWORK_API_SERVER` is empty, DSE uses the IxNetwork on the chassis.

With `docker run`, add `-e IXNETWORK_API_SERVER=<ipaddress> -e restport=11009` before the image name.

## Multiple environment files

If you would like to have multiple environment files, specify which one to use with the `--env-file` option when running Docker Compose. We recommend naming the files with `.local` suffix, as we configured this Git repository to ignore such names. That way they will not cause any conflicts when pulling updates.

For example, to use `env.dfe1.local`:

```bash
docker compose --env-file env.dfe1.local up -d
```