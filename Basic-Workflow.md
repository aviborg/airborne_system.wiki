# Basic Workflow

## The core challenge

You have:

* A **manifest repository** (XML) that lists the commit SHA (or branch) of each subunit.
* Each **subunit** lives in its own Git repo.
* A developer sometimes needs to change **two or more subunits** at once to maintain a consistent build.

You want:

* To **commit both changes together** so the system build (as defined by the manifest) always points to a working combination.
* To **avoid breaking integration** if one subunit is updated without the corresponding one.

---

## Recommended pattern: “Atomic multi-repo update via manifest pinning”

This is how Android, ROS, and many large embedded projects solve it.

### Step-by-step workflow

#### 1. Developer prepares local workspace

Use your manifest XML to populate a workspace containing all relevant subunits:

```bash
repo init -u git@gitlab.example.com:group/manifest.git -b main
repo sync subunitA subunitB
```

(or your own custom script equivalent that reads XML and clones).

#### 2. Developer edits multiple subunits

Make coordinated changes in `subunitA` and `subunitB`:

```bash
cd subunitA
git checkout -b feature/fix_x
# ...edit, commit...
git commit -am "Adjust API in subunitA for new interface"

cd ../subunitB
git checkout -b feature/fix_x
# ...edit, commit...
git commit -am "Update subunitB for new API from subunitA"
```

#### 3. Push feature branches for both subunits

Push both branches to the respective repos:

```bash
git push origin feature/fix_x
```

#### 4. Update the manifest to reference those new branches/commits

In your **top manifest repo**, edit XML:

```xml
<project name="subunitA" revision="feature/fix_x" />
<project name="subunitB" revision="feature/fix_x" />
```

(or point to specific commit SHAs once reviewed and merged).

Commit and push that to a **feature branch** of the manifest repo:

```bash
git add manifest.xml
git commit -m "Manifest: pin subunitA and subunitB to feature/fix_x for API update"
git push origin feature/fix_x
```

Now, the manifest branch `feature/fix_x` represents a consistent, buildable snapshot that includes both coordinated changes.

#### 5. Integration and review

* CI builds and tests this manifest branch as a full system.
* Once it passes, merge both subunit branches and the manifest branch to `main` (or your integration branch) simultaneously.

You can automate this step with GitLab CI or an integration script to merge all repos at once when manifest tests pass.

---

## How to make it “atomic” in practice

Git doesn’t support cross-repo atomic commits *natively*.
But you can achieve *logical atomicity* using the manifest:

* **The manifest commit itself is the atomic reference.**
* CI/CD only builds/test/deploys what’s in the manifest.
* Developers never directly build “main” across repos — only through the manifest version.

So, if you merge the manifest update only after all subunit branches are merged (or if your CI merges them automatically), you never end up in an inconsistent state.

That’s exactly how Android’s repo system, Zephyr, and Yocto manage thousands of interdependent repos.

---

## Implementation details

### Example XML manifest

```xml
<manifest>
  <remote name="origin" fetch="git@gitlab.example.com:group/" />
  <default remote="origin" revision="main" />
  
  <project name="subunitA" path="modules/subunitA" revision="abc123" />
  <project name="subunitB" path="modules/subunitB" revision="def456" />
</manifest>
```

During development, you temporarily pin to feature branches:

```xml
<project name="subunitA" path="modules/subunitA" revision="feature/fix_x" />
<project name="subunitB" path="modules/subunitB" revision="feature/fix_x" />
```

Once merged, the manifest is updated again to point to the new SHAs on `main`.

---

### Optional automation with GitLab CI

You can add a **manifest CI job** that:

1. Parses the manifest XML.
2. Clones each repo at the listed revision.
3. Builds/tests the combined system.
4. On success:

   * Merges the subunit branches to main.
   * Updates manifest on main with the final SHAs.

This ensures true build consistency.

---

### Optional: Use `repo` tool or your own XML manager

You can either:

* Use the Android `repo` tool directly (works perfectly with XML manifests and GitLab).
* Or maintain a Python/Bash script that reads your XML manifest and does the `git clone`/`checkout` logic.

---

### Optional: lock step versioning tags

If you have a tightly coupled set of subunits that always evolve together, you can group them under a “bundle” tag, e.g.:

```
v1.4-system
```

and tag each subunit repo with that tag at consistent points.
Your manifest could refer to these tags instead of raw SHAs.

---

## Advanced variant (two-phase commit simulation)

If you *must* have atomicity across subunit repos at the Git level (e.g., for regulated environments like DO-178C, which you’re working in):

1. **Work in feature branches** in each subunit.
2. **Create a merge commit** on each subunit referencing the manifest commit ID in its message (traceability link).
3. **Merge manifest last**, referencing the subunit merge commits.

This way, traceability is explicit and reproducible for certification.

---

## Summary — The golden rule

> **Never merge subunit commits directly to main unless the manifest that references them passes integration testing.**

Instead, the manifest repo is the authoritative “system state.”
Developers can change multiple subunits by:

* Working on feature branches across subunits,
* Updating the manifest to reference those branches,
* Running integration tests on the manifest branch,
* Merging all once verified.

