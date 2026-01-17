Product Vision
==============

What We're Building
-------------------

john.kibocha.dev is a professional portfolio platform that showcases two distinct yet interconnected professional identities: software engineer and writer.

The platform presents visitors with a unified landing experience where they choose which professional journey to explore. This choice persists throughout their visit, allowing deep immersion in either the developer's technical work or the writer's creative output without distraction from the other.

The Two Worlds
--------------

**Developer Portfolio**

John Kibocha builds software systems. The developer portfolio demonstrates technical capabilities through completed projects, open source contributions, and professional experience. Visitors explore codebases, read technical write-ups, and understand the engineering approach that drives the work.

This section targets potential employers, technical collaborators, and fellow developers seeking to understand John's technical expertise.

**Writer Portfolio**

John Kibocha writes. The writer portfolio showcases articles, blog posts, essays, and published works. Visitors read finished pieces, explore topics of interest, and experience the writing style that defines this creative output.

This section serves readers, editors, potential publishers, and anyone interested in the written work independent of the technical portfolio.

The Core Experience
-------------------

**Unified Landing**

Visitors arriving at john.kibocha.dev see both worlds presented cleanly. The landing page introduces John Kibocha as both engineer and writer, providing clear pathways into each portfolio. No fluff, no marketing speak. Just a clear presentation of two professional identities.

**Persistent Toggle**

Once a visitor selects developer or writer mode, that choice persists. The header changes to reflect the active mode. Navigation options adjust to show relevant content. A simple toggle in the header allows switching between modes at any time.

If someone visits john.kibocha.dev/developer directly, the site automatically sets developer mode. Same for john.kibocha.dev/writer. The URL reflects the current mode, making sharing specific portfolios straightforward.

**Separation Without Isolation**

Each portfolio stands alone. Developer content doesn't clutter the writer experience. Writing samples don't distract from technical projects. Yet both exist within the same platform, unified by a consistent design language and the single identity behind both.

This separation serves a purpose. Technical recruiters care about code, not prose. Literary editors care about writing quality, not React components. Each audience gets exactly what they need without wading through irrelevant content.

Content Management
------------------

A single admin panel at john.kibocha.dev/admin controls all content across both portfolios. John updates project descriptions, adds new articles, modifies experience sections, and manages media assets from one unified interface.

This administrative layer remains invisible to visitors. They experience polished portfolios. John experiences efficient content management without switching between separate systems.

Technology Foundation
---------------------

The entire platform runs on Cloudflare infrastructure. Pages handles frontend deployment. D1 stores content and metadata. R2 manages media assets. Workers power dynamic functionality. Cloudflare Auth secures the admin panel.

This choice eliminates vendor fragmentation. Everything lives within Cloudflare's ecosystem, simplifying deployment, reducing latency, and minimizing operational complexity.

What This Is Not
----------------

**Not a Business Site**

john.kibocha.dev showcases professional work. It is not a landing page for Kibocha Solutions, the business entity. That requires separate infrastructure at kibocha.com (currently kibocha.dev, transitioning to kibocha.com in 2027).

**Not a Blog Platform**

While the writer portfolio includes blog posts and articles, this is not a generic blogging platform. Content serves the specific purpose of demonstrating writing capability and sharing completed work.

**Not a Social Network**

The platform doesn't include comments, social sharing features, or community interaction. Visitors consume content. They don't interact with it beyond reading and exploring.

Success Criteria
----------------

The platform succeeds when:

**Clarity of Separation**

Visitors clearly understand they're viewing either developer or writer content. No confusion about which mode is active. No mixing of contexts.

**Ease of Navigation**

Moving between portfolios feels natural. The toggle is obvious. URLs reflect the current mode. Deep links work as expected.

**Content Presentation**

Projects look professional. Articles read smoothly. Media loads quickly. The design stays out of the way, letting the work speak for itself.

**Administrative Efficiency**

John updates content quickly. The admin panel makes changes straightforward. Publishing new work requires minimal effort.

**Performance**

Pages load fast. Navigation feels instant. Images appear without delay. The platform works flawlessly on mobile devices.

Future Considerations
---------------------

**Kibocha Solutions Migration**

When kibocha.com launches for Kibocha Solutions business operations, john.kibocha.dev remains focused on personal portfolios. The two properties stay independent, with no technical coupling beyond potentially shared design elements.

**Content Growth**

As projects accumulate and articles multiply, the platform scales gracefully. Search functionality may become necessary. Filtering by technology or topic might enhance discoverability.

**Analytics Integration**

Understanding which portfolio gets more traffic, which projects generate interest, and how visitors navigate the site informs future content decisions. Basic analytics become valuable as traffic grows.

Constraints and Assumptions
----------------------------

**Assumptions**

- Visitors want focused experiences, not mixed-content portfolios
- Technical recruiters and literary editors represent distinct audiences
- John maintains both portfolios with regular content updates
- Cloudflare infrastructure provides sufficient capability for all features
- john.kibocha.dev domain remains the primary portfolio location

**Constraints**

- Must work flawlessly on mobile devices (majority of traffic)
- Must load quickly on slow connections (international visitors)
- Must remain maintainable by a single person (John)
- Must avoid vendor lock-in where possible (within Cloudflare ecosystem)
- Must separate clearly from future Kibocha Solutions business site
