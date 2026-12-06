# Exporting SBOMs

Export the SBOMs of many projects in one operation, for example for an audit, for a customer, or to feed another tool.
You can export the projects you select in the project list, or every project that matches the list's filters,
up to your whole portfolio. To export a single project, open it and select **Export** instead.

Exporting requires the `VIEW_PORTFOLIO` [permission](../../reference/permissions.md).
The **Inventory with Vulnerabilities** and **VDR** types also require one of `VIEW_VULNERABILITY`,
`VULNERABILITY_ANALYSIS`, or `VULNERABILITY_ANALYSIS_READ`.
An export only includes projects you can access under [portfolio access control](../../concepts/access-control.md#portfolio-access-control).

Each export produces a ZIP archive. For its layout and for the CSV columns, see
[SBOM exports](../../reference/file-formats.md#sbom-exports).

## Export from the frontend

1. Open **Projects**.
2. Choose the projects to export:
    * To export specific projects, select their checkboxes.
    * To export every project that matches the list, filter the list, for example by searching or by tag.
      Without filters, the export covers every project you can access.
3. Select **Export SBOMs**.
4. Under **Projects**, choose **Selected projects** or **All projects matching the current filters**.
   The option shows how many projects it covers.
5. Choose the **Type** and the **Format**.
    * **JSON** and **XML** produce one CycloneDX SBOM per project. Choose the **CycloneDX Version** as well,
      or keep **Default**.
    * **CSV** produces one table with a row per component of every exported project, for use in a spreadsheet.
      CSV doesn't offer the **VDR** type.
6. Select **Export**.

Dependency-Track opens **SBOM Exports**, where the export runs in the background.

You can select at most 1,000 projects. To export more, use **All projects matching the current filters**.
In the tree view, a selection only includes the projects you can see, so expand a project to include its children.
**All projects matching the current filters** doesn't depend on what the tree view shows. It includes every matching
project, at any level of the hierarchy.

## Download an export

**SBOM Exports** lists your exports, newest first. While an export runs, the page updates its progress every 5 seconds.

| Status | Meaning |
|:-------|:--------|
| **Queued** | The export waits. Dependency-Track runs one export at a time, and BOM processing goes first. |
| **Running** | The export is in progress. |
| **Completed** | The archive is ready. |
| **Completed with errors** | The archive is ready, but Dependency-Track couldn't export some projects. The archive's manifest lists them with the reason. |
| **Failed** | The export stopped. The reason shows under the status. |

When an export completes, select **Download** to save the archive.
Projects deleted while the export runs count as skipped.
Dependency-Track exports each project in the state it has when the export reaches it, so the archive isn't a snapshot of a single moment.

Dependency-Track deletes an export and its archive 24 hours after it completes.
Administrators can change how long exports stay available in the [storage configuration](../../reference/configuration/properties.md#storage).

## Delete an export

Select **Delete** next to the export, then confirm. Deleting a queued or running export also cancels it.

You can have one queued or running export at a time.
To start another one, wait for it to finish, or delete it.

<!-- vale Google.Headings = NO -->
## Export via REST API
<!-- vale Google.Headings = YES -->

The `sbom-exports` resource of REST API v2 runs the same exports. Create an export, poll it until it completes,
then download its content:

=== "Bash"

    ```bash
    API="https://dependency-track.example.com/api/v2"

    EXPORT=$(curl -sSf -X POST "${API}/sbom-exports" \
      -H "X-Api-Key: ${DT_API_KEY}" \
      -H "Content-Type: application/json" \
      -d '{"filter": {"tags_all": ["production"]}, "format": "CSV"}' \
      | jq -r .uuid)

    while true; do
      STATUS=$(curl -sSf -H "X-Api-Key: ${DT_API_KEY}" "${API}/sbom-exports/${EXPORT}" | jq -r .status)
      case "${STATUS}" in
        COMPLETED | COMPLETED_WITH_ERRORS) break ;;
        FAILED) echo "SBOM export failed" >&2; exit 1 ;;
      esac
      sleep 10
    done

    curl -sSf -H "X-Api-Key: ${DT_API_KEY}" -o sbom-export.zip "${API}/sbom-exports/${EXPORT}/content"
    ```

=== "PowerShell"

    ```powershell
    $api = "https://dependency-track.example.com/api/v2"
    $headers = @{ "X-Api-Key" = $env:DT_API_KEY }

    $export = Invoke-RestMethod -Method Post -Uri "$api/sbom-exports" -Headers $headers `
      -ContentType "application/json" `
      -Body '{"filter": {"tags_all": ["production"]}, "format": "CSV"}'

    while ($true) {
      $status = (Invoke-RestMethod -Headers $headers -Uri "$api/sbom-exports/$($export.uuid)").status
      if ($status -in "COMPLETED", "COMPLETED_WITH_ERRORS") { break }
      if ($status -eq "FAILED") { throw "SBOM export failed" }
      Start-Sleep -Seconds 10
    }

    Invoke-WebRequest -Headers $headers -Uri "$api/sbom-exports/$($export.uuid)/content" -OutFile "sbom-export.zip"
    ```

Select the projects with either `project_uuids`, a list of up to 1,000 project UUIDs, or `filter`,
which takes the same filters as listing projects. An empty `filter` selects every project you can access.
`format` defaults to `JSON` and `variant` to `INVENTORY`. Set `spec_version` to choose a CycloneDX version
for `JSON` and `XML`. Leave it out for `CSV`.

Creating an export while you have another one queued or running returns `409 Conflict`.
To cancel and delete an export, send `DELETE` to `/api/v2/sbom-exports/{uuid}`.
For every field and response, see the `Sbom Exports` operations in the [REST API v2 reference](../../reference/api/v2.md).
