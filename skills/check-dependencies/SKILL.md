---
name: check-dependencies
description: Check installed software or a dependency file (requirements.txt, package.json, pom.xml, go.mod) against known vulnerabilities with CyberDetails. Use when the user asks whether a product version or a list of packages is affected.
---

# Check dependencies with CyberDetails

1. Collect each package name and its installed version. If a version is missing, ask for it; do not guess.
2. Note where the versions come from (for example `pypi` for requirements.txt, `npm` for package.json, `maven` for pom.xml, `debian` for dpkg).
3. Call `check_product_versions` once with up to 25 packages and that ecosystem. For a single product, `search_products` gives the catalogue key and `check_product_version` checks it.
4. Report per package: affected, not affected, unknown or conflicting evidence. Name the fixed version only when the result gives one.
5. A package reported as unresolved was not checked. Show the candidate keys and ask the user which one they mean.
6. Zero matches or an unknown verdict is not proof that a version is safe. Say so.
7. For a finding the user wants to understand, call `get_vulnerability` with its `cde_id` and cite the `source_url`.

The tools read stored public records. They do not scan hosts, repositories or networks, and they change nothing.
