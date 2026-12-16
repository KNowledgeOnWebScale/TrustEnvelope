# Trust Envelope

## Specification

The specification is published at https://w3id.org/trustenvelope. Its source is [`spec.bs`](./spec.bs), written for [Bikeshed](https://github.com/speced/bikeshed/).

## Ontology
Ontology can be locally found [here](./trustenvelope.ttl) and is hosted at https://w3id.org/trustenvelope/ontology

The legal extension (te-legal) is defined in [`te-legal.ttl`](./te-legal.ttl), under the namespace `https://w3id.org/trustenvelope/legal/eu#`.

## Examples

The examples support the submitted paper:
* [Age Verification Use Case](./Age-verification.md)
* [Cargo Monitoring Use Case](./Cargo-monitoring.md)


## Contributing

The page at https://w3id.org/trustenvelope is served from the `dist` folder of the `main` branch.
Every change to `spec.bs` therefore needs a new build, committed together with the source.

### Install Bikeshed

This specification builds with Bikeshed 5.1.1 and its data from March 2025.

Bikeshed 5.1.1 pins dependencies that only install cleanly on Python 3.12 or 3.13, so the steps below use [uv](https://docs.astral.sh/uv/) to set up a Python 3.12 environment.

```shell
uv venv --python 3.12 ~/.venvs/bikeshed
uv pip install --python ~/.venvs/bikeshed/bin/python "git+https://github.com/speced/bikeshed@b25686b9f"
git clone --filter=blob:none --no-checkout https://github.com/speced/bikeshed-data /tmp/bikeshed-data
git -C /tmp/bikeshed-data checkout caf0ea5
cp -r /tmp/bikeshed-data/data/. ~/.venvs/bikeshed/lib/python3*/site-packages/bikeshed/spec-data/
```

### Build

```shell
source ~/.venvs/bikeshed/bin/activate
bash build.sh
```

`build.sh` runs `pre.sh`, which empties `dist` and copies `logo.png` and `img/` into it, and then builds `dist/index.html` from `spec.bs`.
A successful build ends with "Successfully generated, with warnings".
Commit and push `spec.bs` and the whole `dist` folder together.

To rebuild on every save while editing, run `bash watch.sh`.
With Docker, `build.docker.sh` and `watch.docker.sh` do the same, given a local image `bikeshed:latest` built from the Bikeshed version above.

## TODOs:

- [ ] publish on Zenodo to get a DOI
  -  [ ] update ontology metadata 