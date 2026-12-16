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


## Building the spec

The page at https://w3id.org/trustenvelope is served from `dist` on `main`, so commit the rebuilt `dist` together with every change to `spec.bs`:

```shell
bash pre.sh
bikeshed --no-update spec spec.bs dist/index.html
```

This spec needs Bikeshed 5.1.1 with its data from March 2025. Newer versions fail on it, and `--no-update` stops 5.1.1 from replacing that data.

<details>
<summary>Installing Bikeshed 5.1.1</summary>

```shell
uv venv --python 3.12 ~/.venvs/bikeshed
uv pip install --python ~/.venvs/bikeshed/bin/python "git+https://github.com/speced/bikeshed@b25686b9f"
git clone --filter=blob:none --no-checkout https://github.com/speced/bikeshed-data /tmp/bikeshed-data
git -C /tmp/bikeshed-data checkout caf0ea5
SD=$(echo ~/.venvs/bikeshed/lib/python3*/site-packages/bikeshed/spec-data)
find "$SD" -mindepth 1 -maxdepth 1 ! -name readonly -exec rm -rf {} +
cp -r /tmp/bikeshed-data/data/. "$SD"/
```
</details>

## TODOs:

- [ ] publish on Zenodo to get a DOI
  -  [ ] update ontology metadata 