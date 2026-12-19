# VirusTotal integration

Notes on wiring VirusTotal enrichment to file integrity events. The API key is never committed. In every example it is shown as the placeholder `<YOUR_API_KEY>`.

## How it works

1. File integrity monitoring (`syscheck`) watches a directory and raises an event on create, modify, or delete, recording the file hash.
2. The VirusTotal integration takes that hash and queries VirusTotal for a reputation verdict.
3. A malicious verdict produces an enriched alert that ties the file, the acting process, and the reputation result together.

## Configuration shape

The integration is declared in the manager configuration. See [ossec-manager.snippet.xml](./ossec-manager.snippet.xml) for the sanitized block. The key fields are the integration name, the API key (placeholder here), and the group it hooks into (`syscheck`).

## Validation

- Staged a standard EICAR test file from the unmanaged staging host.
- Retrieved it with the monitored endpoint so the write landed on the watched path.
- Confirmed the hash lookup returned a malicious verdict and the enriched alert appeared in the dashboard.

## Notes and limits

- A public VirusTotal key is rate limited, so lookups are best suited to a lab or low-volume use.
- Enrichment fires on the hash. A file never written to a watched path, or activity on an unmanaged host, is not enriched. That boundary is part of the visibility gap discussed in the project README.
