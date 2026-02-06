Welcome to the GEAR-Interactive-extension wiki!

# Roadmap & Future Plans

This document outlines the planned features and long-term vision for GEAR Interactive, as well as important considerations for contributors and maintainers.

---

## 🎯 Planned Features

### 1. Double Major Support

**Status**: Not yet implemented  
**Priority**: High

GEAR Interactive currently supports single majors only. Adding double major support will allow students to:

- Track requirements for two majors simultaneously
- Identify overlapping requirements between majors
- Visualize progress toward both degrees in a unified view
- Calculate unit totals that account for shared courses

**Technical Considerations**:

- UI redesign to accommodate two checklists or a combined view
- Logic to handle course overlap (e.g., CMPSC 16 counting for both CS prep and Stats prep)
- Storage schema updates to track major preferences per requirement area
- Testing across all major combinations

---

### 2. Minor Support

**Status**: Not yet implemented  
**Priority**: High

Students with minors need a way to track those requirements alongside their major. Planned functionality includes:

- Dedicated minor checklist section
- Support for multiple minors
- Cross-major course counting (e.g., CMPSC courses counting toward a Statistics minor)
- Display of minor completion percentage

**Technical Considerations**:

- Requirement data for all UCSB minors must be collected and formatted
- UI space allocation (minors may need collapsible sections)
- Logic to prevent duplicate counting across major + minor
- Import logic from GOLD to detect declared minors

---

### 3. College of Letters & Science (L&S) Majors

**Status**: Partially implemented (generic "Major not listed" view)  
**Priority**: High

Currently, GEAR Interactive provides detailed tracking **only** for Engineering majors (CS, CE, EE, ME, ChemE). To serve the broader UCSB community, we plan to add:

- **All L&S majors** (e.g., Economics, Biology, Psychology, Mathematics, etc.)
- Customized requirement checklists for each major
- Major-specific prep courses and upper-division tracking

**Technical Considerations**:

- **Data collection**: Requirement sheets for 70+ L&S majors must be manually transcribed
- **Format variation**: L&S majors have different structures (some have "emphasis areas," some don't)
- **Ongoing maintenance**: L&S majors update curricula independently; we must track changes annually

**Why this is challenging**:

- Unlike Engineering (centralized GEAR publications), L&S majors are managed by individual departments
- No single source of truth for all L&S requirements
- High risk of stale data if not actively maintained

---

### 4. College of Creative Studies (CCS) Majors

**Status**: Not yet implemented  
**Priority**: Medium

CCS students have highly individualized degree plans, making automated tracking more difficult. However, we can still provide value by:

- Offering a **generic CCS view** similar to "Major not listed"
- Allowing students to manually define their own requirements
- Providing GE tracking (CCS students still fulfill GEs)
- Supporting the standard CCS majors (Art, Biology, Chemistry, Computing, Literature, Math, Music, Physics)

**Technical Considerations**:

- CCS students often have custom course plans approved by advisors
- Requirement definitions are less standardized than L&S or Engineering
- May require a "custom major builder" feature

---

### 5. GEAR Lite: A Lightweight Fork

**Status**: Conceptual  
**Priority**: Medium

Not all students need or want full degree tracking. We plan to create **GEAR Lite**, a streamlined version of GEAR Interactive that focuses on **GOLD enhancements only**:

**Features to Include**:

- ✅ Smart GE search with time filters
- ✅ PLAT links injected into GOLD search results
- ✅ Student notes
- ✅ Resource links

**Why GEAR Lite?**

- **Performance**: Lighter codebase = faster load times
- **Simplicity**: Easier to use for students
- **Broader appeal**: Works for any UCSB student regardless of major
- **Lower maintenance**: No need to update major requirements

---

## ⚠️ Maintenance Challenges

### Non-Dynamic Structure

GEAR Interactive's current architecture relies on **static requirement data** (hardcoded in `src/data/`). This design has significant implications:

#### Why It's a Problem

1. **Manual Updates Required**: Every time UCSB changes a major requirement (e.g., "ENGR 101 no longer required"), the data files must be manually updated.
2. **No Live Sync**: The extension cannot pull requirement data from an official UCSB API (because none exists).
3. **Version Creep**: Students using old versions of the extension may see outdated requirements.
4. **Scaling Issues**: Adding 70+ L&S majors means 70+ files to maintain.

#### Mitigation Strategies

- **Timed Audits**: Set a recurring calendar reminder to review GEAR publications and L&S catalog changes.
- **Community Contributions**: Encourage students to submit PRs when they notice outdated data.
- **Versioned Releases**: Tag each major update with the academic year (e.g., `v2.0-2025-26`).
- **Deprecation Warnings**: Add UI alerts when the extension is >1 year old.

#### Long-Term Solution

- **UCSB API Partnership**: Possible scenario is partnering with UCSB IT to access official requirement data via API. This would require:
  - Official approval from UCSB
  - Legal agreements (data usage, liability)
  - Maintenance of API endpoints by UCSB
  - This might make the extension heavyweight and more vulnerable security-wise

---

## 📅 Suggested Implementation Order

**Phase 1: Core Expansion**

1. Add double major support
2. Add minor tracking
3. Refactor data structure to support shared requirements

**Phase 2: College Expansion** (Q3 2026)

1. Add top 10 most popular L&S majors (Economics, Biology, Psychology, etc.)
2. Create "Major not listed" improvements (custom requirement builder)

**Phase 3: GEAR Lite** (Q4 2026)

1. Fork repository
2. Strip down to GOLD-focused features
3. Publish as separate extension

**Phase 4: Long-Term Maintenance** (Ongoing)

1. Annual requirement audits
2. CCS major support (if demand exists)
3. Explore opportunities

---

## 🤝 How You Can Help

If you're interested in contributing to any of these goals:

1. **Data Collection**: Help transcribe requirement sheets for L&S majors into JSON format.
2. **UI Design**: Propose mockups for double major/minor views.
3. **Testing**: Test new features across different majors and edge cases.
4. **Documentation**: Improve this roadmap or write setup guides for new contributors.

See [CONTRIBUTING.md](../CONTRIBUTING.md) to get started!

---

## Questions or Suggestions?

Have ideas for features not listed here? Open a [GitHub Discussion](https://github.com/nacsoprog/GEAR-Interactive-extension/discussions) or submit feedback via our [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSd_1g-EkIGq2Sca-fnsjkoDQ0gIm9k_dsRwc62bCCLcvaa71A/viewform?usp=header). or gear.interactive.help@gmail.com (custom email just for this).

---

**Last Updated**: February 2026  
**Maintainers**: GEAR Interactive Team (just me)
