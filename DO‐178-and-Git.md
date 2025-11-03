# DO-178 and Git

## 1. What DO-178C Requires for Configuration and Traceability

### The standard’s key objectives (simplified)

Under DO-178C **Section 11 – Configuration Management** and **Section 7 – Software Life Cycle Data**, you must be able to:

1. **Uniquely identify** every software configuration item (SCI).
   → Source code files, models, data, tools, build scripts, etc.
2. **Reproduce any certified build** exactly.
   → Means you must know *which version* of each subunit, tool, and configuration was used.
3. **Maintain bidirectional traceability** between:

   * Requirements ↔ design ↔ code ↔ tests ↔ results
   * The specific *baselined version* that implemented and verified those.
4. **Prevent unauthorized or unverified changes** (configuration control).

So, the certification authority (EASA/FAA) must be able to say:

> “Show me exactly what source and data built software release 1.0, and the corresponding verification evidence.”

---

## 2. Mapping these needs to Git/GitLab concepts

| DO-178C concept                   | Git/GitLab mechanism                                                                           |
| --------------------------------- | ---------------------------------------------------------------------------------------------- |
| Software configuration item (SCI) | Git repository, directory, or file                                                             |
| Baseline / Software version       | Git **tag** or GitLab **release**                                                              |
| Configuration index / manifest    | XML manifest or manifest repo commit                                                           |
| Change control record             | Merge request (MR) or issue linked to commit                                                   |
| Verification record               | CI job logs, test reports, or traceability matrix artifacts                                    |
| Traceability data                 | Cross-links between commits, requirements, tests, and releases (in GitLab or exported reports) |

---

## 3. Using **Tags** for baselines and verification control

### Types of tags

1. **Subunit tags**

   * Each subunit repo gets its own tags for local baselines.
   * Example: `subunitA_v2.3.0`.

2. **System integration tag (manifest level)**

   * The manifest repo gets a **system tag** (e.g., `System_Baseline_2025-10-28`).
   * This tag points to a specific manifest commit that pins all subunit SHAs.
   * That manifest commit *is the configuration index* under DO-178C.

3. **Certification / SOI release tags**

   * For deliverables to the authority, you can add separate annotated tags like `SW_VER_1.0_SOI4` that are immutable and linked to signed artifacts.

### Tagging workflow

When the system build passes verification:

1. **Freeze all subunits**

   * Create annotated tags in each subunit repo at the verified commits:

     ```bash
     git tag -a subunitA_v2.3.0 -m "DO-178C baseline for system release 1.0"
     git push origin subunitA_v2.3.0
     ```
   * Repeat for all subunits used in the build.

2. **Freeze the manifest**

   * Update the manifest XML to reference those exact tags:

     ```xml
     <project name="subunitA" revision="subunitA_v2.3.0"/>
     <project name="subunitB" revision="subunitB_v1.4.5"/>
     ```
   * Commit and tag the manifest:

     ```bash
     git commit -am "Baseline manifest for SW_VER_1.0"
     git tag -a SW_VER_1.0 -m "System baseline for software version 1.0"
     git push origin SW_VER_1.0
     ```

3. **Create a GitLab Release**

   * From the GitLab UI or API, create a release from the `SW_VER_1.0` tag.
   * Attach the **build artifacts** (binary images, verification reports, configuration index PDF, etc.).
   * Add release notes describing what requirements, MRs, and test results are included.

---

## 4. How traceability is maintained with this setup

| Traceability Need                              | How it’s achieved                                                                                                                                                           |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identify code implementing a requirement       | Link Git commits or merge requests to requirement IDs in your requirements tool (e.g., DOORS, Polarion, Jama) using commit message conventions like `Implements: REQ-1234`. |
| Identify tests verifying a requirement         | Store test case IDs in verification scripts, link results to test reports attached to the same GitLab release.                                                              |
| Identify configuration used to build a release | Manifest tag (`SW_VER_1.0`) + subunit tags define the full set of commits.                                                                                                  |
| Show verification evidence                     | Artifacts uploaded to GitLab release (test logs, coverage reports, static analysis reports).                                                                                |
| Rebuild capability                             | CI pipeline uses manifest tag to recreate exact workspace (`git checkout SW_VER_1.0` → parse XML → checkout pinned subunit tags).                                           |
| Change control                                 | Merge requests link commits, reviews, and approvals to specific requirement/test changes; GitLab audit trail keeps full history.                                            |

---

## 5. Configuration Index & Build Record generation

A **Configuration Index (CIx)** document is required under DO-178C §11.13 — listing every configuration item, its version, and its location.

You can **generate this automatically** from your manifest and Git tags:

Example generated CIx entry:

| Item     | Type   | Repository                      | Commit/Tag        | Path                | Notes                             |
| -------- | ------ | ------------------------------- | ----------------- | ------------------- | --------------------------------- |
| SubunitA | Source | `git@gitlab:group/subunitA.git` | `subunitA_v2.3.0` | `/modules/subunitA` | Flight control law implementation |
| SubunitB | Source | `git@gitlab:group/subunitB.git` | `subunitB_v1.4.5` | `/modules/subunitB` | Sensor input module               |
| ...      | ...    | ...                             | ...               | ...                 | ...                               |

You can output this from a Python or MATLAB script that reads your manifest XML and uses `git rev-parse` to resolve commit SHAs.
Export it to PDF as part of your automated release pipeline, and attach it to the GitLab Release page.

---

## 6. Integration with CI/CD (GitLab pipelines)

### Example DO-178C-compliant pipeline stages

| Stage          | Objective                                 | DO-178C section |
| -------------- | ----------------------------------------- | --------------- |
| `verify_model` | Model-in-the-loop verification (Simulink) | §6.3, §11.8     |
| `code_gen`     | Autocode generation (model to source)     | DO-331          |
| `build`        | Compile source to binary                  | §11.8           |
| `test`         | Execute verification tests                | §6.4            |
| `baseline`     | Tag repos + generate configuration index  | §11.13          |
| `release`      | Create GitLab release + upload artifacts  | §11.16          |

Each pipeline run for a release candidate:

* Uses the manifest to fetch exact subunit commits.
* Builds and tests.
* On success, runs a “baseline” job that creates annotated tags and generates the CIx document.
* The “release” job publishes these to GitLab and marks the tag as protected.

This satisfies the *software configuration control* objective.

---

## 7. Example folder/tagging policy

| Level                        | Example Tag         | Description                                           |
| ---------------------------- | ------------------- | ----------------------------------------------------- |
| Subunit repo                 | `subunitA_v1.3.2`   | Local tested baseline of a single subunit             |
| System (manifest)            | `SYS_R1.3.2`        | Integrated system baseline referencing subunit tags   |
| Formal certification release | `SW_VER_1.0`        | FAA/EASA deliverable with full verification completed |
| Development iteration        | `INT_2025-10-29_01` | Temporary internal integration test baseline          |

---

## 8. Example traceability chain (end-to-end)

1. **Requirement REQ-321** in DOORS is implemented in `subunitA`.
2. Merge request **!54** in GitLab fixes REQ-321 → commit `abc123`.
3. Manifest commit `man_0456` includes `subunitA@abc123` and `subunitB@def789`.
4. CI pipeline builds manifest `man_0456`, runs tests, uploads report `VER_321_results.pdf`.
5. Manifest is tagged `SYS_R1.4.0`.
6. GitLab Release `SW_VER_1.0` created from `SYS_R1.4.0`, attaching:

   * Configuration Index (auto-generated)
   * Requirements traceability matrix
   * Verification evidence
   * Build log
7. Certification authority can now reproduce that build and verify traceability from REQ-321 → code → test → result → release.

---

## 9. Bonus: linking GitLab issues, MRs, and requirements

If your requirements are in GitLab itself (using *GitLab Requirements* or issues):

* Add metadata in commit messages:

  ```
  Implements: #REQ_123
  Verified-by: #TEST_567
  ```
* Use GitLab’s built-in *Requirements Traceability Report* (Premium feature) or export your own.

If requirements live externally (e.g. DOORS, Polarion), maintain a bidirectional mapping table (CSV/XML) exported during release.

---

## 10. Key certification takeaway

> **The manifest tag + subunit tags = configuration index.**
> **The GitLab Release = baselined, traceable software configuration item.**

As long as you:

* Protect release tags (immutable)
* Keep manifest XMLs and verification evidence under version control
* Generate a configuration index and traceability report automatically

…you’ll satisfy DO-178C’s configuration management and traceability objectives — even with thousands of distributed subunits.
