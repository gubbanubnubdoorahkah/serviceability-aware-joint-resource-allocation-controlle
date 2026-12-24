# Experimental Data for Auditable Federated IoT Execution under Deadlines

Research evidence for the Computer Networks v16 submission, *Auditable Federated IoT Execution under Deadlines: TCP Flow Organization, Pacing and Delivered Work*.

- `research_data_index.csv` maps each archive to its evidence scope and records its size and SHA-256. `MANIFEST.sha256` covers every file distributed alongside this README except the manifest itself.
- Primary network evidence: `WAN240_review.zip` (public-link runs), `TCP360_review.zip` (transport comparison), `WAN_flow_v6_evidence.zip` (flow pools and sender scheduling), and `NetEm_e2e_and_qualification.zip` (120 fixed-plan end-to-end runs and qualification records). Public-link, emulated, and simulated results are distinct. Earlier NetEm diagnostics are not confirmatory runs.
- The remaining archives cover the CPU prototype, simulator and frozen inputs, baseline adaptations, workload accounting, stress tests, and equal-successful-work confirmation. Third-party dataset provenance is documented in the study records; this bundle is not a replacement for the original datasets.
- Extract both `FL_review_evidence_part1.zip` and `FL_review_evidence_part2.zip` into the same directory to reconstruct the evidence tree. Each part has its own member checksum manifest. The split omits the legacy protected manuscript folder and replaces the original root manifest with the two part manifests. All other archive files are unchanged from the submission evidence.
- For GitHub upload, extract the download bundle locally and upload this folder's files together. Each file is under 25 MB; the outer download ZIP is for distribution only.
