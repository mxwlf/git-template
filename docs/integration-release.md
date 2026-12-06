# Integration, acceptance, and release baseline

The template validates pull requests and commits integrated into `develop`.
The build and release stages below are the contract for a derived project.
See [branch policies](branch-policies.md) for the live GitHub rules and
[development checks](development.md#ci-providers) for provider triggers.

## Intended flow

1. Open a pull request from a short-lived branch into `develop`. Require the
   [three PR checks and an approving review](branch-policies.md#how-changes-move). A direct push
   to `develop` is blocked by the shipped policy.
2. A push to `develop`, including a merged pull request, runs `acceptance` on
   that exact commit. Initially `make acceptance` runs `make ci`; projects can
   extend it with a broader suite. A later push must not cancel an earlier
   acceptance run if that commit could become a release candidate.
3. Select an accepted `develop` commit, assign the candidate an immutable
   version and build its release artifact once. Record the source commit,
   version, artifact digests and build provenance. Keep the artifact and its
   evidence in durable storage with an explicit retention and access policy.
4. Test that exact candidate and retain a verdict tied to its commit and
   artifact digest. Release creation must require successful acceptance for the
   selected commit and candidate; a green run for a different commit or a
   rebuilt artifact is insufficient. A failed or incomplete gate must not
   silently produce a successful release.
5. Record the accepted candidate as a release eligible for distribution. Publish
   or deploy those verified bytes to the chosen destination. Advance `main` to
   the promoted source commit after the project's required destinations have
   passed verification.

The Git foundation implements steps 1 and 2 only. It does not ship a product,
create candidates or releases, publish packages, deploy services, or advance
`main`. A derived project must implement steps 3–5 and explicitly connect each
gate. Neither a `develop` push nor a green acceptance result is a release.

A candidate may be stored in a draft release or another durable candidate
store while testing. The chosen mechanism must prevent mutation or detect and
reject it. Mark the candidate eligible for distribution only after both source
and candidate acceptance succeed. Promotion must verify the acceptance
evidence and provenance for the exact artifact it is about to publish or
deploy. Manual approval can add a gate but does not replace that verification.

A release may include several accepted pull requests, and `develop` can advance
while a candidate is being tested. Select and verify the immutable commit and
artifact, rather than assuming the latest branch tip is still the candidate.
Do not use hashes alone as proof of origin: a manifest and its contents can be
replaced together. Verify an attestation or another trusted provenance record.

Retries must reuse the accepted artifact or fail on a conflict; do not overwrite
already-released bytes with a rebuild. NuGet registries and other destinations
may transform artifacts, so document which digest is verified at each boundary.
Promotion and recording `main` are separate operations: if promotion succeeds
and recording fails, report the actual deployed or published version and repair
the record without publishing again.

A rollback is also a promotion. A protected `main` that only fast-forwards
cannot point back to an older deployed commit. The deployment or publication
record must remain the source of truth when a rollback or partial failure means
`main` cannot represent the active version; changing that policy needs an
explicit decision. Concurrent promotions must not let an older run overwrite a
newer one accidentally.

## Phase inputs, outputs, and gates

These names are the shared contract for Make targets and their pipeline phases.
Each phase passes its result and the identity it verified to the next phase.

| Target | Inputs | Outputs | Gate |
| --- | --- | --- | --- |
| `ci` | PR revision under review and target branch | Check results for that revision | The required checks and review policy must pass before merge. |
| `acceptance` | Exact commit pushed to `develop` | Source acceptance verdict tied to the repository, commit, and trusted run | Required post-integration checks must pass for the selected commit before candidate creation. |
| `candidate` | Accepted source commit, source acceptance evidence, and a resolved version | Immutable artifact or bundle, manifest with digests, and build provenance | Verify source acceptance for that commit and reserve the version for this candidate identity. Store the candidate for reuse. |
| `candidate-acceptance` | Stored candidate, manifest, and build provenance | Candidate acceptance verdict tied to its commit, version, and artifact or manifest digest | Verify identity, integrity, and provenance before testing. Required candidate checks must pass on those exact bytes. |
| `release` | Stored candidate, source and candidate acceptance evidence, and required release evidence such as the SBOM | Release record that identifies the verified candidate and marks it eligible for distribution | Verify both acceptance results, provenance, and required evidence against the selected candidate. Reuse the accepted artifact. |
| `publish` | Release record, stored candidate and evidence, and named destination | Destination-specific publication or deployment record with identity, version, digest, and verification result | Verify the release and artifact before promotion, satisfy destination approvals, and verify the resulting version or digest before recording success. |
| `record-release` | Release identity and verified promotion records for the destinations that govern `main` | `main` updated to the released source commit, or a recorded failure explaining the pending update | Require success at the declared destinations and check that the branch update is authorized and safe against concurrent promotions. |

`ci` and `acceptance` are implemented in this foundation. The targets
`candidate`, `candidate-acceptance`, `release`, `publish`, and `record-release`
each report `not implemented` and exit with status 2 until a downstream project
replaces their recipes. Each placeholder runs independently.

### Develop while release is disabled

Keep running `make check`, `make ci`, and `make acceptance` as release support
is built. These targets run independently of the release placeholders and SBOM
generation. Downstream teams can exercise implemented phases in a development
workflow and record unfinished phases as skipped. Keep public release and
promotion disabled until the required phases are implemented, including
recording the released source when the project uses `main` for that purpose.
Track each unfinished gate in the project's work list with an owner and the
evidence it must produce. If a new check is still being built, run it as an
optional job until it can report a real result on every protected PR.
In the release workflow, require valid evidence from every earlier gate before
creating a public release, publishing an artifact, or deploying it. A skipped
phase supplies no evidence and cannot satisfy a release gate.

Downstream implementations and pipeline jobs must explicitly connect and
verify the relevant commit, version, artifact digest, provenance, and results.
Failed, missing, or skipped required checks block the dependent phase. A trusted
run reference should identify the issuing repository and workflow and the run
and attempt, or the equivalent in the chosen CI system. A project that uses a
separate artifact store must preserve that link when it copies the evidence.

## Downstream versioning checklist

- [ ] **Choose the version authority and trigger.** Document who selects the
  source commit, what starts candidate creation, and where the version comes
  from. Freeze the release version before building so it matches any version
  embedded in the artifact. If the artifact embeds a prerelease version,
  promoting that artifact preserves the embedded version. A different embedded
  version requires a new candidate and its own acceptance.
- [ ] **Define the release identity and tags.** Establish the namespace in
  which the version is unique, such as package ID plus version. Bind it to the
  exact source commit and artifact digests. Document when the version is
  reserved, when a tag is created, and when a release becomes public. A tag or
  draft created early is a reservation and carries no acceptance verdict.
- [ ] **Define retry and conflict behavior.** Retry a release with its stored
  artifact and matching evidence. An existing version with a different digest
  is a conflict. Record which artifact identity and digest each boundary verifies
  if a destination transforms the uploaded bytes.
- [ ] **Define promotion and recovery.** Name the destination or set of
  destinations that must pass verification before `main` advances. Track
  outcomes per destination so a retry can finish an incomplete promotion or
  repair `main` after a recording failure. Preserve the destination's release
  record as the source of truth when rollback leaves `main` ahead of production.

## Downstream SBOM checklist

This checklist applies to projects that ship artifacts. The Git baseline defines
no `sbom` target (a software bill of materials). A downstream project can add a failing `sbom` placeholder while
its generator is being built and leave it out of the development checks. Keep
the release gate closed for any deliverable that requires an SBOM until the
generator supplies verifiable evidence.

- [ ] **Define the subject and scope.** Identify each independently promotable
  deliverable by name, version, and target platform where applicable. State
  whether the inventory covers packaged components, runtime contents, resolved
  build dependencies, or a documented combination. A build dependency graph
  and the runtime contents of a packaged deliverable can differ.
- [ ] **Generate from the finished candidate.** Provide a `make sbom` target
  using the finished artifact and the resolved dependency data appropriate to
  its scope. Write output under the project's ignored artifacts directory.
  Choose the generator and format for the deliverable and destination.
- [ ] **Bind and retain the evidence.** Record the artifact digest and associated
  SBOM digest together in a trusted manifest or attestation. Keep the SBOM with
  the candidate and its release evidence. Before `release`, verify that every
  required SBOM is present, readable in its declared format, and bound to the
  selected deliverable. Block release if that verification fails.
- [ ] **Define optional PR checks.** If CI uses an SBOM to detect drift, document
  the comparison input and what fails the check. For example, compare the
  inventory to a reviewed baseline, or compare the resolved dependencies to the
  committed lockfile. The release SBOM follows the accepted candidate.

## What is shared and what varies

| Shared baseline | Project-specific implementation |
| --- | --- |
| PR validation, post-integration acceptance, and separate entry points | Test commands, toolchain, runtime, and acceptance depth |
| Candidate identified by source commit, version, and artifact digest | Package, executable, site archive, container image, or other output |
| Evidence and provenance checked before release and promotion | SBOM generator, signing service, registry, deployment environment, and credentials |
| Promote tested bytes and record the successfully promoted source | Destination-specific verification, rollback, and authorization |
| Read-only PR jobs and minimal rights in trusted jobs | Availability of scanning, attestations, and branch policy on the hosting account |

## Enable promotion deliberately

Start by proving the complete flow with an isolated destination. Verify the
run that built the candidate, the checks against the stored artifact, and the
identity and version observed at the destination. Test a retry and a failure
before enabling publication. Configure approval and credentials only for the
trusted jobs that need them.

The shipped `main` ruleset contains no automation bypass. If promotion needs
one, document the authorized identity and exactly when it may update the
branch. Verify the release evidence before giving that job authority. Treat
recording a release on `main` as a separate step that can be retried without
republishing the artifact. See [branch policies](branch-policies.md).
