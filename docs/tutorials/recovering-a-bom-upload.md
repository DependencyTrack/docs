# Recovering from a BOM upload error

In this tutorial, we will use the Dependency-Track API to upload a CycloneDX BOM
that lacks a component name. We will trace the error to a single component,
check its name against a sample build record, and verify the result in the project inventory.

## What we need

- A local [quick start](quickstart.md) instance with no project named `codec-demo`.
- An API key for that instance with the `BOM_UPLOAD` and `PROJECT_CREATION_UPLOAD`
  [permissions](../reference/permissions.md). We store the key in the `DT_API_KEY` environment variable.
- Bash and curl.
- The [ehbom 0.1.1 release archive](https://github.com/EmbedHarbor/ehbom/releases/tag/v0.1.1)
  for Linux or macOS. We [verify the archive](https://github.com/EmbedHarbor/ehbom/blob/v0.1.1/docs/releasing.md)
  and extract it into a new directory.

We open a terminal in the extracted `ehbom` directory. It contains the executable
and two synthetic files we will use, `testdata/bom.json` and `testdata/facts.json`.

## Finding the missing field

We define a function so both uploads use the same project name and version.
We send only the BOM to Dependency-Track.

```bash
upload() {
  printf 'X-Api-Key: %s\n' "$DT_API_KEY" |
    curl -sS -H @- -F 'projectName=codec-demo' -F 'projectVersion=1.0' \
      -F 'autoCreate=true' -F "bom=@$1;type=application/json" \
      -w '\nHTTP %{http_code}\n' http://localhost:8080/api/v1/bom
}

upload testdata/bom.json
```

Dependency-Track returns HTTP 400. The `errors` array tells us where to look.

```text
/components/0: required property 'name' not found
```

We inspect the first entry in `components` and the corresponding build record.

```bash
cat testdata/bom.json
cat testdata/facts.json
```

The component has the `bom-ref` value `codec-4` and version `2.4.1`.
The record for build `build-142` maps `codec-4` to `lumen-codec`.
The error identifies the missing field. The build record supplies its value.

## Reviewing the correction

We use ehbom to preview the changes locally.

```bash
./ehbom plan testdata/bom.json --facts testdata/facts.json --out plan.json
./ehbom preview plan.json
```

We check both entries in `plan.proposal.operations`. The plan adds `lumen-codec` at
`/components/0/name` and increments the BOM version from `7` to `8`.
The component version stays at `2.4.1`.

If both changes match, we run the next command and paste the `approvalSha256`
value from the preview without the quotation marks.

```bash
read -r approval
```

We apply the plan and check the result against the original BOM.

```bash
./ehbom apply testdata/bom.json --facts testdata/facts.json \
  --plan plan.json --accept-plan "$approval" --out-dir result
./ehbom reassess testdata/bom.json --bundle result
```

We see `FORMAT` and `VALID` in the output. The original file stays intact.

## Checking the inventory

We upload the new revision.

```bash
upload result/revised.json
```

Dependency-Track returns HTTP 200 and a processing token.
We open **Projects**, select version `1.0` of `codec-demo`, and open **Components**.
Once the import finishes, the inventory shows `lumen-codec` at version `2.4.1`.

To follow an import from a script, see [Uploading BOMs](../guides/user/uploading-boms.md).
