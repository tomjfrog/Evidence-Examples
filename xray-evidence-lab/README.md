# How Xray scan results become AppTrust evidence

Xray and AppTrust are different systems. Xray scans binaries and produces findings. AppTrust groups those binaries into an application version and moves that version through a lifecycle. Evidence is the link between them: a signed statement that someone observed or asserted something about a specific artifact.

This is a model for where to put a gate, which subject to attach a claim to, and why a scan that ran still fails a rule. It is not a procedure.

## A scan result and an attestation are not the same thing

A finding is a snapshot. Scan the same binary next week against an updated vulnerability database and the result can change. That is what Xray is for.

An evidence record stays put. It records a predicate, a subject, a provider, and a time, and it is signed. It records who claimed what. It does not say the artifact is safe.

"The image was scanned and came back clean" goes stale. "On this date, this provider asserted this inventory for this digest" stays true, so it can travel with a release.

### When Xray writes evidence on its own

Xray writes evidence at two documented triggers: a release-level object is created and scanned, or an application version is promoted.

Promoting an application version creates scan-result evidence and a bill of materials. It also records a signed promotion attestation. That attestation comes from Artifactory, not from Xray.

Nothing in the docs says a standalone package scan writes evidence. Scanning a package by itself probably gives you findings and no attestation. That is a guess from a missing trigger, so treat it as open.

The platform calls its own records internal evidence and uploaded records external evidence. The difference is who made the claim.

There is no generic step that turns scanner output into a predicate. Xray writes its own evidence directly. A conversion path exists only for the external tools JFrog has integrated. If you want an SBOM that Xray produced bound to a subject as a signed claim, the pipeline has to do that. You choose which output is worth keeping, and which subject it describes.

## Xray only scans what you index

Xray does not scan a repository, build, or artifact until you index it. Indexing is per resource type. Indexing a repository does not index builds or release-level objects.

A finding becomes a violation only when a watch ties that resource to a policy. Indexing decides what gets looked at. A watch decides what the findings mean.

Evidence does not care whether Xray indexed the subject. You can attach evidence to something that was never scanned, and you can scan something and attach nothing. If you want a pipeline that is both scanned and governed, you have to line those two scopes up yourself.

They fail in different ways. A gate that calls Xray during promotion only works if Xray is up. There is a setting that lets promotion continue when Xray is enabled but unreachable. A gate that reads evidence is looking at a record that is already stored.

## The predicate type is the contract

An evidence record has a payload (the predicate) and a predicate type. The type is a URI. A gate, a graph view, or another consumer matches that exact string to decide whether this is the claim it wants. Nothing else in the record does that job.

A valid SBOM attached under a type nobody matches is signed and useless. Nothing errors. The rule just never passes.

The version in the URI counts. `.../cyclonedx/sbom/v1.4` does not match a rule looking for `.../cyclonedx/sbom/v1.6`. If the producer and the rule disagree on the string, the rule never fires, and you get almost no signal that this is why.

### Categories

| Category | What it groups |
|---|---|
| Security | Vulnerability findings, bills of materials, and vulnerability-exploitability statements |
| Quality | Test results, static-analysis and code-quality results, integration test outcomes |
| Workflow | Build information, promotion and distribution records, signatures, provenance attestations |
| Audit | Approvals, human and automated, plus review or committer attestations |
| Custom | Any predicate type the platform does not recognise |

Categories let you ask "what security claims are on this version?" without knowing every URI.

Custom still works as a contract. A rule keyed on that exact string will match. A category view will not show the record. Register the type under a category if you want it visible to someone browsing the graph. Registration is added on top of the built-in mapping, so the built-in types stay where they are.

## Creating a version does not copy evidence

An application version groups artifacts, packages, builds, release-level objects, and other application versions. Creating it does not copy their evidence. The version has its own evidence. Each part keeps its own. You can reach all of it from the version.

Attach a claim to the subject it is actually about:

| Subject | What the claim covers | Attach it for |
|---|---|---|
| Package or artifact | That binary, wherever it shows up | Composition, and findings from build time |
| Build | One build run | Inputs, environment, how it was produced |
| Application version | That one release | Approvals, a composed inventory, stage changes |

A package SBOM is a fact about the package. Attach it once, when you build the package. Every application version that includes the package can see it.

An approval is a fact about this assembly. Put it on the application version. It does not apply to any other version.

Packages and builds exist before the application version does, so attach there first. Attach anything about the assembly after the version exists.

This is the usual reason a rule never fires. A rule looks at the resource it is evaluating, and sometimes at the parent application. Evidence created before a version exists is not assigned to that version. It shows up because of the link, not because anyone moved it. "It is in the graph somewhere" does not mean the gate can see it.

## An SBOM is a report until you attach it

An exported SBOM is a report. You can generate it again whenever you want. Six months later it may not match, and the file does not say whether it describes the binary you shipped.

Sign that same file and attach it to a subject, and it becomes a claim: this party asserted this inventory for this digest at this time. The content can be identical. What changed is the binding. Checking an unbound SBOM tells you the file parses. Checking a bound one tells you who stood behind that inventory for that binary.

Composition does not change after the build. Vulnerability data does. Keep exploitability as its own claim next to the inventory, so you can re-check vulnerabilities without rewriting the inventory.

A CycloneDX SBOM from Xray lists vulnerabilities, not violations. A vulnerability is a fact about a component. A violation is a verdict against your policy, and policies differ by organisation and change over time. Leave the verdicts out of the provenance record.

### What promotion does with that record

A version moves through stages (DEV, QA, STAGING, PROD, for example). Evidence stays on its subjects, so it comes along. You do not re-attach it at each stage.

At a stage boundary you are checking claims that already exist: is what has been asserted about this version and its parts enough to enter the stage? Scan once, at build time, while you still have the source and the toolchain. Enforce against that record at every later boundary.

Promotion also writes new evidence. The platform signs the transition itself, and it generates internal scan and inventory evidence. The graph grows as the version moves. By the last stage you have a signed history of what was asserted along the way. That history is the provenance.

## A gate checks the graph

Three objects:

- A template is reusable check logic, with parameters.
- A rule sets the parameter values.
- A policy binds the rule to a scope, a stage boundary, and an action. Scope is global, one project, or one application. The boundary is entering or leaving a stage.

The check itself is small. Has this claim been made, with this predicate type, from this provider, about this resource or its parent application? The gate does not scan again, and it does not open the payload looking for a verdict.

So the scan can run in the pipeline, where the source and the toolchain are available, and the gate can run later without knowing how the scan was done. Either side can be down while the other runs.

The gate only sees type, provider, and subject, which is why the URI has to match exactly. One rule is one condition. Several required claims means several policies. Longer to configure, easier to see which condition failed.

### Warning mode and blocking mode

Same evaluation, different result. In warning mode the gate reports and promotion continues. Use that to confirm producers and rules share a predicate type before you block a release on a mismatch. Blocking mode stops the promotion.

A bad rule in warning mode gives you a bad report. The same rule in blocking mode stops a release. Change modes on purpose.

A passing pipeline does not prove the gate works. You get the same result if the gate matches nothing, or never runs. Prove it by promoting something that should be refused, and checking that it is refused.

## Use application versions

Release Bundles and application versions can both carry release-level evidence, and both work with Xray. Application versions are where the governance model is being built. Going forward, Release Bundles will not be the focus of improvements or changes.

The clearest docs on internally generated scan evidence are still the Release Bundle pages. Use them to understand the mechanism. Build new work on the application version. Composition, linkage, and scan or inventory evidence at a release-level trigger all carry over.

An application version can include other application versions, gates can target it by application, and the lifecycle is part of the object. If you want the record to accumulate across an application's history, you need an object that has one.

## Open questions

The docs do not answer these, and the answer changes how you would build the pipeline.

- Does a package scan by itself ever write evidence? Every documented trigger is a release-level object or a promotion. If a package scan writes a record, the pipeline attaches less. If it does not, every lasting claim about a package has to be attached on purpose.
- Which predicate-type version does internal inventory evidence use? The category list and the built-in rules do not obviously agree. If the strings differ, the rule never fires.
- When promotion writes evidence, does it land on the application version or on the parts? That decides which rules can see it.
- If you register a custom predicate type under a category, do records already attached get reclassified, or only new ones? That decides whether you can fix the categories after the fact.

## Further reading

Governance docs cover AppTrust, Evidence, and Release Bundles. Security docs cover Xray.

- [Evidence Management](https://docs.jfrog.com/governance/docs/evidence-management)
- [View Evidence](https://docs.jfrog.com/governance/docs/view-evidence)
- [The Application Version Evidence Graph](https://docs.jfrog.com/governance/docs/view-the-application-version-evidence-graph)
- [AppTrust Quickstart](https://docs.jfrog.com/governance/docs/apptrust-quickstart)
- [Create an Application Version](https://docs.jfrog.com/governance/docs/create-an-application-version)
- [Promotion through the Lifecycle](https://docs.jfrog.com/governance/docs/promote-an-application-version)
- [Lifecycle Policy Management](https://docs.jfrog.com/governance/docs/lifecycle-policy-management)
- [Rules](https://docs.jfrog.com/governance/docs/rules)
- [Out-of-the-Box Rules](https://docs.jfrog.com/governance/docs/apptrust-out-of-the-box-rules)
- [Waivers](https://docs.jfrog.com/governance/docs/waivers)
- [Scan Binaries](https://docs.jfrog.com/security/docs/scan-binaries)
- [SBOM Export](https://docs.jfrog.com/security/docs/sbom-export)
- [Index Xray Resources](https://docs.jfrog.com/security/docs/index-xray-resources)
- [Scanning Release Bundle v2 with Xray](https://docs.jfrog.com/governance/docs/scan-release-bundle-v2-versions-with-xray) describes the internal scan and inventory evidence in the most detail. It is written against Release Bundles, which is not the object to build on.
