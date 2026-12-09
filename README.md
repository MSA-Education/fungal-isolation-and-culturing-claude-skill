# Fungal Isolation and Culturing

### An AI-assisted reference for fungal isolation, cultivation, and preservation

**Mycological Society of America | Education Committee**

### **Cite as:**
[![DOI](https://zenodo.org/badge/github/1490305355.svg)](https://doi.org/10.5281/zenodo.25022142)

Zahn, G. (2026). Fungal Isolation and Culturing: An AI-Assisted Reference for Claude (Version v1.0.1) [Computer software]. Zenodo. https://doi.org/10.5281/ZENODO.25022142


## Overview

Fungal Isolation and Culturing is a custom skill for [Claude](https://claude.ai/), an AI assistant developed by Anthropic. It provides specialized reference information on fungal isolation, culture media, cultivation methods, and long-term preservation.

The skill helps students, educators, and researchers explore cultivation approaches for a broad diversity of fungi, including groups that are difficult to isolate or maintain using conventional laboratory methods.

Once installed, the skill allows Claude to consult a structured collection of mycological reference materials when answering questions about fungal cultivation.

The resource is particularly useful for exploring methods associated with aquatic fungi, marine fungi, extremophiles, and other unusual fungal taxa.

## What can this skill do?

The skill provides reference information and guidance for:

- **Fungal isolation:** Approaches for recovering fungi from soil, water, wood, plant tissues, and other environmental samples.
- **Culture media:** Selection and preparation of fungal growth media, including specialized formulations.
- **Taxon-specific cultivation:** Methods and considerations for cultivating diverse fungal groups.
- **Aquatic and marine fungi:** Isolation methods for freshwater, marine, and deep-sea environments.
- **Advanced cultivation:** Reference information on in situ cultivation, iChip methods, and approaches for recovering difficult-to-culture organisms.
- **Culture preservation:** Long-term storage, cryopreservation, lyophilization, and maintenance of fungal isolates.
- **Troubleshooting:** Identifying potential reasons for unsuccessful cultivation and exploring alternative approaches.

The skill includes general cultivation references and specialized information covering 19 taxonomic or ecological groups.

---

## Installation

This resource can be installed in **Claude** (the web application) or **Claude Code**.

No programming experience is required to use the skill in Claude's web application.

### Option 1. Install in Claude (web application)

**Recommended for most users.**

1. Open the [Releases page](https://github.com/MSA-Education/fungal-isolation-and-culturing-claude-skill/releases).
2. Select the latest release.
3. Under **Assets**, download `fungal-isolation-and-culturing.zip`.
4. Open [Claude](https://claude.ai/) and sign in.
5. Navigate to **Customize → Skills**.
6. Select the option to upload a custom skill.
7. Upload the downloaded ZIP file.
8. Confirm that the skill has been installed and enabled.

**That's it!** You can now ask Claude questions about fungal isolation, cultivation, and preservation.

The ZIP contains the skill definition (`SKILL.md`) and all supporting reference materials. You do not need to extract or modify the files before uploading them.

**Note:** The location of custom skill settings may vary depending on your Claude interface and subscription. Some interfaces manage skills through a Plugins menu.

For current instructions, consult [Anthropic's guide to using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Option 2. Install in Claude Code

Users of Claude Code can install the skill locally.

1. Open the [Releases page](https://github.com/MSA-Education/fungal-isolation-and-culturing-claude-skill/releases).
2. Download `fungal-isolation-and-culturing.zip` from the latest release.
3. Extract the ZIP file.
4. Place the extracted skill folder in your personal Claude Code skills directory:

   `~/.claude/skills/`

The resulting directory should look like this:

```text
~/.claude/
└── skills/
    └── fungal-isolation-and-culturing/
        ├── SKILL.md
        └── references/
            ├── isolation-protocols.md
            ├── marine-water-column-supplement.md
            ├── media-recipes.md
            ├── preservation-storage.md
            └── taxon-specific/
                └── [19 additional reference files]
```

If the downloaded ZIP extracts directly into `SKILL.md` and `references/`, create the `fungal-isolation-and-culturing` folder yourself and place both inside it.

Start a new Claude Code session. The skill should be available automatically when relevant questions arise.

You can also invoke it explicitly using:

`/fungal-isolation-and-culturing`

For additional information, see [Anthropic's Claude Code skills documentation](https://code.claude.com/docs/en/skills).

---

## Using the skill

Once installed, ask Claude questions about fungal isolation, cultivation, or preservation.

The skill is designed to activate when relevant questions arise. You do not need to mention it by name each time.

### Example questions

**Culture media selection**

> What culture media would you recommend for isolating fungi from coastal seawater?

**Environmental isolation**

> What approaches can I use to isolate fungi from decaying leaves collected in a freshwater stream?

**Unusual fungal taxa**

> What are the main challenges associated with cultivating arbuscular mycorrhizal fungi?

**Culture preservation**

> What preservation methods are appropriate for a fungal isolate that does not produce spores?

**Advanced cultivation**

> Explain how in situ cultivation approaches such as iChip might help recover fungi that are difficult to culture using conventional methods.

**Deep-sea fungi**

> I'm interested in isolating fungi from deep ocean water. What cultivation approaches should I consider, and what are the major challenges?

Claude can consult the skill's reference materials when responding to these questions.

You can also ask Claude to identify which reference files informed its recommendations.

---

## Reference materials

The skill contains information derived from the following foundational reference:

Foster, M. S., Bills, G. F., & Mueller, G. M. (Eds.). (2004). *Biodiversity of Fungi: Inventory and Monitoring Methods*. Academic Press.

Additional scientific literature informs the marine water-column and advanced cultivation supplement.

The reference materials are organized into general methodological guides and taxon-specific documents.

### General references

- `isolation-protocols.md` — General approaches to fungal isolation from environmental samples.
- `media-recipes.md` — Culture media formulations and preparation.
- `preservation-storage.md` — Culture maintenance, preservation, and storage.
- `marine-water-column-supplement.md` — Marine water-column sampling, specialized cultivation methods, and in situ cultivation approaches.

### Taxon-specific references

The `references/taxon-specific/` directory contains 19 guides covering fungal groups and ecological associations, including aquatic fungi, arbuscular mycorrhizal fungi, endophytes, extremophiles, macrofungi, yeasts, lichens, and others.

These files are available to Claude through the installed skill.

---

## Important limitations

This skill is intended as an educational and research reference.

Its responses are generated by an AI system and may contain errors, omissions, or outdated information.

Users should independently verify protocols, reagent concentrations, cultivation conditions, and safety requirements against appropriate primary literature and institutional laboratory procedures before implementation.

The skill does not replace laboratory training, biosafety review, or professional judgment.

---

## Authorship and citation

**Original creator:** Geoffrey Zahn  
**Affiliation:** William & Mary  
**Curated by:** Mycological Society of America Education Committee

This educational resource is distributed through the MSA Education GitHub organization.

The original creator retains authorship. The MSA Education Committee maintains the repository and coordinates publication and updates.

The resource will be archived through [Zenodo](https://zenodo.org/), which provides a permanent DOI and recommended citation.

Until a DOI is available, please credit the original creator and link to this repository when using or adapting the resource.

---

## License

This resource is distributed under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license, subject to any separately identified third-party rights.

Users may share and adapt the original material with appropriate attribution.

The original creator retains copyright.

[View the CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

---

## Maintenance and contributions

This repository is maintained by the **Mycological Society of America Education Committee**.

Questions, corrections, and suggestions for improvements may be submitted through the repository's GitHub Issues page.

The Education Committee coordinates updates and maintains published versions of this resource.

For additional educational resources, visit the [Mycological Society of America](https://msafungi.org/).
