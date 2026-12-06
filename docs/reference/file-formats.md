# File Formats

## CycloneDX

Dependency-Track's primary file format is [CycloneDX](https://cyclonedx.org/), a
lightweight, security-focused Bill of Materials specification. CycloneDX is the only
format supported for **uploading** SBOMs to Dependency-Track.

Supported CycloneDX serialisations:

| Format | Content-Type |
|:-------|:-------------|
| JSON | `application/vnd.cyclonedx+json` |
| XML | `application/vnd.cyclonedx+xml` |

All versions of the CycloneDX BOM specification are supported for upload.

Dependency-Track also **generates** CycloneDX documents in several forms:

| Document type | Requested with | Description |
|:-------------|:---------------|:------------|
| BOM | `GET /api/v1/bom/cyclonedx/project/{uuid}`, the default variant | A full software bill of materials reflecting the current component inventory of a project, with its services and dependency graph. |
| BOM with vulnerabilities | The same endpoint with `variant=withVulnerabilities` | The inventory, plus the vulnerabilities affecting its components. One entry per vulnerability, listing every affected component. Carries no analysis decisions. |
| VDR | The same endpoint with `variant=vdr` | A Vulnerability Disclosure Report containing full vulnerability data for a project's components, and the analysis decisions recorded for them. |
| VEX | `GET /api/v1/vex/cyclonedx/project/{uuid}` | A Vulnerability Exploitability Exchange document containing analysis decisions (states, justifications) for a project's findings. |

To export the SBOMs of many projects in one archive, see [SBOM exports](#sbom-exports).

The BOM endpoint requires the `VIEW_PORTFOLIO` [permission](permissions.md), and its
`withVulnerabilities` and `vdr` variants require one of `VIEW_VULNERABILITY`,
`VULNERABILITY_ANALYSIS`, or `VULNERABILITY_ANALYSIS_READ` as well. For the contents of a VEX or a
VDR, and for the rules a VEX upload follows, see
[VEX and VDR documents](vex-and-vdr.md).

## SBOM exports

An SBOM export, created with **Export SBOMs** in the project list or with the `sbom-exports` resource of
REST API v2, downloads as a ZIP archive. Its format is one of `JSON`, `XML`, or `CSV`.

### Archive entries

| Entry | Format | Content |
|:------|:-------|:--------|
| `manifest.json` | All | The export and the outcome for each of its projects. |
| `sboms/<name>_<version>_<uuid>.cdx.json` | `JSON` | One CycloneDX BOM per exported project. |
| `sboms/<name>_<version>_<uuid>.cdx.xml` | `XML` | One CycloneDX BOM per exported project. |
| `components.csv` | `CSV` | One row per component of every exported project. |

In entry names, `<name>` and `<version>` are the project's name and version. Every run of characters other than
letters, digits, `.`, `_`, and `-` becomes `_`, and each part keeps at most 100 characters.
For a project without a version, the entry name has no `_<version>` part.

CycloneDX BOMs in an export are the same documents that the single-project export produces for the
export's type and CycloneDX version.

### Manifest

`manifest.json` has two top-level fields.

`export` describes the export:

| Field | Description |
|:------|:------------|
| `uuid` | UUID of the export. |
| `format` | `JSON`, `XML`, or `CSV`. |
| `variant` | `INVENTORY`, `INVENTORY_WITH_VULNERABILITIES`, or `VDR`. |
| `spec_version` | CycloneDX version of the BOMs. `null` for `CSV`. |
| `projects_total` | Number of projects in the export. |
| `projects_exported` | Number of exported projects. |
| `projects_skipped` | Number of projects that no longer existed when the export reached them. |
| `projects_failed` | Number of projects whose SBOM failed to build. |
| `created_at` | Creation time, in milliseconds since the Unix epoch. |
| `completed_at` | Completion time, in milliseconds since the Unix epoch. |

`projects` lists every project of the export, oldest project first:

| Field | Description |
|:------|:------------|
| `uuid` | UUID of the project. |
| `name` | Name of the project. |
| `version` | Version of the project, or `null`. |
| `status` | Outcome for the project. See the following table. |
| `file` | Archive entry that holds the project's data, or `null` when the archive holds none. |
| `failure_reason` | Present when `status` is `failed` or `missing`. |
| `exported_at` | Export time of the project, in milliseconds since the Unix epoch. Present for exported projects. |

| Status | Description |
|:-------|:------------|
| `exported` | The archive holds the project's data. |
| `skipped` | The project no longer existed when the export reached it. |
| `failed` | Building the project's SBOM failed. |
| `missing` | The export no longer held the project's file at download time, for example because the export expired during the download. |
| `pending` | The export failed before it reached the project. |

<!-- vale Google.Headings = NO -->
### CSV columns
<!-- vale Google.Headings = YES -->

`components.csv` has a header row, followed by one row per component of every exported project.

| Column | Description |
|:-------|:------------|
| `project_uuid` | UUID of the project. |
| `project_name` | Name of the project. |
| `project_version` | Version of the project. Empty when the project has no version. |
| `component_uuid` | UUID of the component. |
| `group` | Group, namespace, or vendor of the component. |
| `name` | Name of the component. |
| `version` | Version of the component. |
| `type` | CycloneDX component type, such as `library` or `operating-system`. |
| `scope` | `required`, `optional`, or `excluded`. |
| `purl` | Package URL of the component. |
| `cpe` | CPE of the component. |
| `licenses` | The license expression, or the IDs or names of the component's licenses. |
| `sha256` | SHA-256 hash of the component. |
| `supplier` | Name of the component's supplier. |
| `author` | Author of the component. |
| `vulnerabilities` | IDs of the vulnerabilities that affect the component, without suppressed findings. Only for `INVENTORY_WITH_VULNERABILITIES`. |
| `vulnerability_count` | Number of IDs in `vulnerabilities`. Only for `INVENTORY_WITH_VULNERABILITIES`. |

The `VDR` variant isn't available for `CSV`.

The file follows [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) with these properties:

* The encoding is UTF-8, and the file starts with a byte order mark.
* Lines end with CRLF.
* Fields with more than one value separate them with `; `.
* Double quotes enclose values that contain `,`, `;`, `"`, or a line break.
* Values that start with `=`, `+`, `-`, `@`, a tab, or a carriage return start with an added `'`,
  so that spreadsheet applications don't run them as formulas. For example, the npm scope `@types`
  appears as `'@types`.

## Finding Packaging Format (FPF)

The Finding Packaging Format (FPF) is a Dependency-Track-native JSON format for
exporting findings. It is used primarily to integrate with platforms that cannot
consume the REST API directly.

### Structure

An FPF document contains four top-level fields:

| Field | Description |
|:------|:------------|
| `version` | The FPF format version. |
| `meta` | Information about the Dependency-Track instance that generated the file. |
| `project` | Project metadata (name, version, UUID). |
| `findings` | Array of finding records, each linking a component to a vulnerability and including the current analysis state. |

Each finding record includes the affected component's coordinates, the vulnerability
details (ID, source, severity, CVSS vectors, CWEs), the current analysis state and
justification, and a matrix identifier that uniquely identifies the (project, component,
vulnerability) triple.

### API Endpoint

```text
GET /api/v1/finding/project/{uuid}/export
```

Requires the `VIEW_VULNERABILITY` permission.

### Version History

| FPF Version | Dependency-Track Version | Changes |
|:------------|:------------------------|:--------|
| v1.0 | Initial | Baseline format. |
| v1.1 | v4.5 | Added `cwes` array to support multiple CWEs per vulnerability. |
| v1.2 | v4.8.0 | Removed `allBySource` and internal `id` fields from aliases. |
| v1.3 | v4.14.0 | Added optional CVSS vectors (`cvssV2Vector`, `cvssV3Vector`, `cvssV4Vector`) and OWASP Risk Rating vector fields. |
