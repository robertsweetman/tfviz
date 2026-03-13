# Plan: Azure DevOps Pipeline for Inframap TF State Visualization

## TL;DR

Create an Azure DevOps pipeline (single YAML file) that pulls Terraform state from an Azure Storage backend and generates a visual infrastructure diagram using [Inframap](https://github.com/cycloidio/inframap). Output is published as a pipeline artifact (PNG/SVG) and surfaced on the build summary Extensions tab.

## Context

- Workspace: `/Users/robert.sweetman/Documents/GitHub/tfviz` (empty repo, just `.git`)
- Inframap Docker image: `cycloid/inframap` (has graphviz pre-installed, latest release v0.8.0)
- Azure provider supported (basic: resources + connections, no grouping/external nodes/IAM)
- TFState versions 3 and 4 supported
- State lives in Azure Storage Account (remote backend)
- Terraform init needed to connect to backend
- User has/will have an Azure DevOps service connection
- User wants output visible in Azure DevOps pipeline output (not just downloadable)

## Output Visibility Strategy

Azure DevOps can't render images inline in pipeline logs. Three-pronged approach:

1. **Pipeline artifact** — downloadable PNG/SVG
2. **Build summary (Extensions tab)** — markdown via `##vso[task.uploadsummary]`
3. *(Optional)* **ASCII in logs** — `graph-easy` for terminal-rendered graph

## Steps

### Phase 1: Pipeline File

1. **Create `azure-pipelines.yml`** in repo root

2. **Step: Terraform Init** — `AzureCLI@2` task with service connection, runs `terraform init` against repo's TF config

3. **Step: Pull State** — `terraform state pull > $(Build.ArtifactStagingDirectory)/state.tfstate`
   - Depends on step 2

4. **Step: Generate Diagram** — Use `cycloid/inframap` Docker container:

   docker run --rm -v $(Build.ArtifactStagingDirectory):/opt
   --entrypoint "/bin/ash" cycloid/inframap
   -c './inframap generate /opt/state.tfstate | dot -Tpng > /opt/inframap.png'

   Also generate SVG. Use `--raw` flag as fallback if smart graph is empty. Use `--clean=false` to keep unconnected nodes.

   - **Alternative (no Docker):** Download inframap binary from GitHub Releases + apt-get install graphviz
   - Depends on step 3

5. **Step: Publish Artifact** — `PublishPipelineArtifact@1`, artifact name `inframap-diagram`

   - Depends on step 4

6. **Step: Upload Build Summary** — Create markdown file, use `##vso[task.uploadsummary]` for Extensions tab

   - Depends on step 4, parallel with step 5

7. *(Optional)* **Step: ASCII in Logs** — `apt-get install libgraph-easy-perl`, pipe DOT to `graph-easy`

   - Parallel with steps 5-6

### Phase 2: Configuration & Triggers

1. **Pipeline variables/parameters** — TF working directory, backend config, optional flags (`--raw`, `--clean`, `--connections`)

2. **Triggers** — `trigger: none` + manual/scheduled. Optionally trigger on `*.tf` changes.

## Relevant Files

- `azure-pipelines.yml` — new file (entire pipeline)
- Terraform config in repo — read-only (for `terraform init`)

## Verification

1. Run pipeline manually, check `inframap-diagram` artifact has valid PNG
2. Check Extensions tab for build summary markdown
3. If graph empty, re-run with `--raw` flag
4. Verify `terraform state pull` produces valid JSON (TFState v3 or v4)

## Decisions

- Docker approach (recommended for Microsoft-hosted `ubuntu-latest`) vs. binary download (for self-hosted without Docker)
- `--raw` flag off by default; enable if Azure resources not well-recognized
- Scope: single YAML file, no custom extensions, no infra changes

## Further Considerations

1. **Agent type:** Self-hosted without Docker → use binary download approach
2. **Large state files:** Use `--connections=false` or `--raw` with filtering; test locally first
3. **Multiple environments:** Template with matrix strategy for dev/staging/prod
