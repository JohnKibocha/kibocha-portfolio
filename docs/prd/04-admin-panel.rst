Admin Panel
===========

Purpose
-------

The admin panel at john.kibocha.dev/admin provides John Kibocha with efficient content management across both portfolios through a single, unified interface.

This administrative layer remains completely invisible to public visitors. Only authenticated users access these tools.

Core Functionality
------------------

**Content Management**

Create, edit, and delete content across both portfolios:
- Developer projects and descriptions
- Writer articles and posts
- Experience and skills information
- Media assets (images, PDFs, documents)
- About sections and bios

**Publishing Workflow**

Control content visibility and state:
- Draft mode for work-in-progress content
- Preview functionality before publishing
- Schedule future publication dates
- Unpublish or archive outdated content
- Feature/unfeature content for landing pages

**Media Management**

Upload and organize media assets:
- Project screenshots and diagrams
- Article images and graphics
- Profile photos and logos
- PDFs of published work
- Any supporting documents

**Metadata Management**

Update content metadata efficiently:
- Publication dates and timestamps
- Category and tag assignments
- SEO metadata (titles, descriptions)
- Author attribution for collaborative work
- External publication links and credits

User Experience Requirements
-----------------------------

**Simple Authentication**

Login using Cloudflare Auth or similar secure authentication. No complex multi-step verification for the sole admin user (John).

**Intuitive Interface**

Content management feels natural. Creating new articles mirrors familiar blogging platforms. Editing projects follows logical workflows. No extensive training required.

**Fast Operations**

Creating new content takes seconds, not minutes. Editing existing content loads instantly. Saving changes happens quickly. Publishing content deploys immediately or on schedule.

**Mobile Capable**

While primary admin work happens on desktop, urgent edits or quick updates work on mobile devices. Critical functionality remains accessible on phones.

**Preview Functionality**

Changes preview accurately before publication. Preview matches public view exactly. Multiple preview modes (desktop, tablet, mobile) show responsive behavior.

**Error Prevention**

Confirmation dialogs prevent accidental deletion. Unsaved changes trigger warnings. Invalid inputs get clear, helpful error messages.

Content Types Managed
----------------------

**Developer Projects**

Each project entry includes:
- Project title and slug
- Short description (for listings)
- Long description (for detail pages)
- Technology stack tags
- Problem, approach, outcomes sections
- Code snippets or repository links
- Screenshot uploads
- Live demo URL if applicable
- Publication date
- Featured status toggle

**Writer Articles**

Each article entry includes:
- Article title and slug
- Subheading or deck
- Full article body (rich text editor)
- Publication date
- Topic categories and tags
- External publication details if applicable
- Featured status toggle
- Reading time estimate (auto-calculated)
- Draft/published status

**Experience Entries**

Each experience entry includes:
- Company name
- Position title
- Start and end dates (or "Present")
- Company description
- Key contributions
- Technologies used
- Team size and collaboration details

**Skills**

Each skill entry includes:
- Technology name
- Category (language, framework, tool)
- Proficiency level
- Years of experience
- Currently used vs. previously used

**Media Assets**

Each media upload includes:
- File upload
- Descriptive name
- Alt text for accessibility
- Category or usage tags
- Association with projects or articles

Publishing Workflow
-------------------

**Draft Creation**

New content starts as draft by default. Drafts remain invisible to public visitors. John can preview drafts at any time.

**Preview Before Publishing**

Comprehensive preview shows exactly how content will appear publicly. Preview works for both portfolios, reflecting the toggle state and mode-specific styling.

**Publication**

Publishing makes content visible immediately. Publication timestamp records when content went live. Published content can return to draft status if needed.

**Scheduling**

Optional future publication dates queue content for automatic publication. Scheduled content appears as "scheduled" in admin panel with clear publication time.

**Archiving**

Archived content remains in database but doesn't appear in public listings. Archived URLs remain accessible if shared previously. Option to make archived content return 404 or redirect.

Technical Requirements
----------------------

**Authentication**

Secure authentication using Cloudflare Access or similar. Session management keeps John logged in appropriately. Automatic logout after inactivity period.

**Data Storage**

Content stored in Cloudflare D1 database. Media assets stored in Cloudflare R2. Configuration and metadata in version-controlled files where appropriate.

**Rich Text Editing**

Article content uses rich text editor supporting:
- Headings and subheadings
- Bold, italic, links
- Code blocks with syntax highlighting
- Block quotes and lists
- Image insertion
- Basic formatting

**Markdown Support**

Optional Markdown input for technical users comfortable with plain text formatting. Markdown renders to rich text in published articles.

**Media Upload**

Drag-and-drop file upload. Automatic image optimization. File size limits appropriate for web delivery. Progress indicators for large uploads.

**URL Management**

Automatic slug generation from titles. Manual slug editing for SEO optimization. Slug uniqueness validation prevents duplicates.

**Search and Filtering**

Find existing content quickly through search and filters. Filter by type, status, date, category. Sort by various fields.

What's Not Included
-------------------

**Multi-User Management**

No user roles or permissions. This admin panel serves a single user (John). No need for editor roles, contributor roles, or approval workflows.

**Comments or Interaction**

No comment moderation features. The portfolios don't include comments or visitor interaction.

**Analytics Dashboard**

Basic metrics might appear, but detailed analytics remain in external tools (Cloudflare Analytics, Google Analytics if implemented).

**A/B Testing**

No built-in experimentation tools. Content presents consistently to all visitors.

**Email Campaign Management**

Newsletter management (if implemented) stays separate from this admin panel or uses minimal integration to third-party service.

**SEO Analysis**

No built-in SEO scoring or optimization suggestions. External tools handle SEO analysis.

Administrative Workflows
------------------------

**Creating New Developer Project**

1. Navigate to Projects section
2. Click "New Project"
3. Fill in required fields (title, description, tech stack)
4. Upload screenshots or diagrams
5. Add detailed sections (problem, approach, outcomes)
6. Preview content
7. Publish immediately or save as draft

**Publishing Writer Article**

1. Navigate to Articles section
2. Click "New Article"
3. Write or paste content
4. Add headline, subheading, categories
5. Upload associated images if needed
6. Preview article
7. Publish immediately or schedule for later

**Updating Experience**

1. Navigate to Experience section
2. Select existing entry or create new
3. Update fields as needed
4. Save changes
5. Preview developer portfolio to verify appearance
6. Publish updates

**Managing Featured Content**

1. Navigate to Featured Content section
2. See current featured projects and articles
3. Toggle featured status on/off for items
4. Reorder featured items by drag-and-drop
5. Preview landing pages to verify changes
6. Publish updated featured status

**Uploading Media**

1. Navigate to Media section
2. Drag files to upload area or click to browse
3. Add alt text and descriptions
4. Categorize or tag media
5. Files automatically optimize and upload to R2
6. Copy media URLs for use in content

Security Considerations
-----------------------

**Access Control**

Admin panel accessible only to authenticated users. Authentication persists across admin pages. Timeout after inactivity period.

**Data Validation**

All inputs validated server-side. XSS prevention for rich text content. SQL injection prevention for database queries.

**HTTPS Only**

Admin panel accessible only via HTTPS. No plain HTTP allowed for administrative operations.

**Audit Logging**

Track content changes, publication events, media uploads. Log includes timestamp, action type, affected content.

**Backup Strategy**

Regular automated backups of database content. Media assets backed up from R2. Ability to restore from backup if needed.

Success Criteria
----------------

**Efficiency**

Creating or updating content takes less than 5 minutes for typical changes. Publishing happens in seconds.

**Reliability**

Changes save successfully. Media uploads complete without errors. Preview accurately reflects published content.

**Simplicity**

John uses the admin panel without referring to documentation. Interface feels intuitive after initial familiarization.

**Performance**

Admin panel loads quickly. Form submissions respond promptly. Media uploads show progress clearly.

**Maintenance Burden**

Admin panel requires minimal ongoing maintenance. Updates deploy smoothly. No constant bug fixes or patches needed.
