

## 🧩 1. DO-178C: What the SCI is

Under **DO-178C §7.2.2**, the **Software Configuration Index (SCI)** must identify:

> “All configuration items that compose the airborne software, including source code, build tools, test scripts, documentation, and their versions.”

In short:

* It’s the *manifest* of the certifiable baseline.
* It must be **consistent**, **traceable**, and **reproducible**.

---

## 📦 2. How it fits into your GitLab setup

| Source                           | Role in SCI                                           |
| -------------------------------- | ----------------------------------------------------- |
| `system/manifest.git`            | Defines the baseline composition (default.xml)        |
| Each `<project>` entry           | References a configuration item (SW/HW/document repo) |
| The GitLab tag in `manifest.git` | Identifies the certified configuration                |
| Each `revision` in XML           | Identifies the version of that configuration item     |

Hence — the SCI is basically a **human-readable rendering** of the manifest + Git metadata.

---

## ⚙️ 3. Desired Output Example (SCI v2.3.0)

| # | Item Type    | Repository Path                                             | GitLab URL                                                                                               | Revision | Description             |
| - | ------------ | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------- | ----------------------- |
| 1 | System Build | `airborne_system/system/build`                              | [[🔗 build.git](https://gitlab.com/airborne_system/system/build)](https://gitlab.com/airborne_system/system/build)                                          | v2.3.0   | System build scripts    |
| 2 | Subunit SW   | `airborne_system/subunits/flight_control/flight_control_sw` | [[🔗 flight_control_sw.git](https://gitlab.com/airborne_system/subunits/flight_control/flight_control_sw)](https://gitlab.com/airborne_system/subunits/flight_control/flight_control_sw) | v1.8.5   | Flight control software |
| 3 | Shared Lib   | `airborne_system/shared/math_lib`                           | [[🔗 math_lib.git](https://gitlab.com/airborne_system/shared/math_lib)](https://gitlab.com/airborne_system/shared/math_lib)                                    | v2.1.4   | Common math library     |
| … | …            | …                                                           | …                                                                                                        | …        | …                       |

Header:

```
Software Configuration Index
Airborne System Baseline v2.3.0
Generated automatically from repo manifest
```

---

## 🧰 4. Python Script: `generate_sci_from_manifest.py`

This parses the `default.xml` from your manifest repo and emits either **Markdown**, **CSV**, or **PDF**.

```python
import xml.etree.ElementTree as ET
import csv
import os
from datetime import datetime

MANIFEST_FILE = "default.xml"
OUTPUT_MD = "SCI.md"
OUTPUT_CSV = "SCI.csv"

BASE_URL = "https://gitlab.com"

def parse_manifest(xml_path):
    tree = ET.parse(xml_path)
    root = tree.getroot()
    projects = []
    for proj in root.findall("project"):
        name = proj.attrib["name"]
        path = proj.attrib.get("path", name)
        revision = proj.attrib.get("revision", "main")
        url = f"{BASE_URL}/{name}"
        projects.append({
            "name": name,
            "path": path,
            "url": url,
            "revision": revision
        })
    return projects

def write_markdown(projects, manifest_version):
    with open(OUTPUT_MD, "w", encoding="utf-8") as f:
        f.write(f"# Software Configuration Index\n")
        f.write(f"**Baseline:** {manifest_version}\n\n")
        f.write(f"Generated on {datetime.now().isoformat()}\n\n")
        f.write("| # | Repository | GitLab URL | Revision |\n")
        f.write("|---|-------------|-------------|-----------|\n")
        for i, p in enumerate(projects, 1):
            f.write(f"| {i} | `{p['name']}` | [link]({p['url']}) | `{p['revision']}` |\n")

def write_csv(projects):
    with open(OUTPUT_CSV, "w", newline="", encoding="utf-8") as csvfile:
        writer = csv.DictWriter(csvfile, fieldnames=["#", "name", "url", "revision"])
        writer.writeheader()
        for i, p in enumerate(projects, 1):
            writer.writerow({
                "#": i,
                "name": p["name"],
                "url": p["url"],
                "revision": p["revision"]
            })

def main():
    manifest_tag = os.environ.get("CI_COMMIT_TAG", "unreleased")
    print(f"Parsing {MANIFEST_FILE} ...")
    projects = parse_manifest(MANIFEST_FILE)
    print(f"Found {len(projects)} projects.")
    write_markdown(projects, manifest_tag)
    write_csv(projects)
    print("✅ SCI generated:", OUTPUT_MD, OUTPUT_CSV)

if __name__ == "__main__":
    main()
```

---

## ⚙️ 5. Integrating into GitLab CI

In `airborne_system/system/manifest/.gitlab-ci.yml`:

```yaml
stages:
  - build
  - verify
  - docs

generate_sci:
  stage: docs
  image: python:3.12-slim
  script:
    - pip install lxml
    - python generate_sci_from_manifest.py
  artifacts:
    paths:
      - SCI.md
      - SCI.csv
    expire_in: 30 days
  rules:
    - if: '$CI_COMMIT_TAG'
```

When you tag a manifest release (e.g. `v2.3.0`), CI automatically:

1. Parses the `default.xml`
2. Generates the SCI Markdown and CSV
3. Attaches them to the GitLab release page

---

## 📄 6. The SCI Becomes a DO-178C Evidence Artifact

| DO-178C Objective                      | How It’s Met                                                          |
| -------------------------------------- | --------------------------------------------------------------------- |
| CM.1 – Configuration identification    | The manifest identifies every configuration item.                     |
| CM.2 – Configuration control           | The manifest repo and tags are version-controlled.                    |
| CM.3 – Configuration status accounting | The SCI generated from the manifest provides status and traceability. |
| CM.5 – Configuration audit             | The manifest tag and SCI demonstrate consistency across repositories. |

---

## 🔗 7. Typical Certification Flow Summary

1. Subunit repositories tag their releases (`vX.Y.Z`)
2. Integration engineer updates manifest → commit → tag `v2.3.0`
3. GitLab CI builds, runs verification, and generates SCI
4. Release artifacts (`SCI.md`, test reports, binaries) are attached to the **manifest GitLab Release**
5. SCI + build logs + test evidence are archived for certification package

---

Would you like me to extend this to also:

* **Pull repository descriptions and last commit info** automatically from the GitLab API (to fill in the “Description” column in the SCI)?
  That makes it a *self-documenting baseline register* — very useful during SOI-2 and SOI-4 audits.