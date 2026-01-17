# Product Requirements Document (PRD)

## John Kibocha Dual Portfolio Platform

This directory contains the complete Product Requirements Document for john.kibocha.dev, a dual-portfolio platform showcasing John Kibocha's work as both a software engineer and a writer.

### Structure

- **[index.rst](index.rst)** - PRD table of contents and quick reference
- **[00-product-vision.rst](00-product-vision.rst)** - High-level product vision and core experience
- **[01-user-personas.rst](01-user-personas.rst)** - Target audiences and user journeys
- **[02-developer-portfolio.rst](02-developer-portfolio.rst)** - Developer portfolio requirements
- **[03-writer-portfolio.rst](03-writer-portfolio.rst)** - Writer portfolio requirements
- **[04-admin-panel.rst](04-admin-panel.rst)** - Admin panel functionality and workflows
- **[05-technical-approach.rst](05-technical-approach.rst)** - Technology stack and architecture approach

### Documentation Format

All PRD documents use **reStructuredText (.rst)** format following enterprise documentation standards. These files can be built into HTML documentation using Sphinx.

### Reading Order

**For High-Level Understanding:**
1. Start with [00-product-vision.rst](00-product-vision.rst)
2. Review [01-user-personas.rst](01-user-personas.rst) to understand target audiences
3. Skim [05-technical-approach.rst](05-technical-approach.rst) for technology choices

**For Implementation:**
1. Read [02-developer-portfolio.rst](02-developer-portfolio.rst) for developer features
2. Read [03-writer-portfolio.rst](03-writer-portfolio.rst) for writer features
3. Read [04-admin-panel.rst](04-admin-panel.rst) for administrative functionality
4. Reference [05-technical-approach.rst](05-technical-approach.rst) for technical decisions

**For Stakeholders:**
- Read [00-product-vision.rst](00-product-vision.rst) only
- Optionally review [01-user-personas.rst](01-user-personas.rst)

### Building Documentation

To build HTML documentation from these RST files:

```bash
# Install Sphinx
pip install sphinx sphinx-rtd-theme

# Build documentation
cd docs
sphinx-build -b html prd build/prd

# View in browser
open build/prd/index.html
```

### Version

- **Version:** 1.0.0
- **Date:** January 18, 2026
- **Author:** John Kibocha

### Status

**Current Status:** Draft - Initial requirements definition

**Next Steps:**
- Review and approval
- Technical architecture design
- Implementation planning
- Development sprint planning
