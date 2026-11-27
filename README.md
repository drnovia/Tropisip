# TROPISIP

**GOOD JUICE. GOOD VIBES.**

TROPISIP Juice's working knowledge base for brand identity, product references, marketing strategy, creative production, social media operations, and approval-controlled promotion.

This repository is intended to keep the brand consistent, product information accurate, campaign work organized, and publishing decisions under the owner's control.

> **Repository status note:** The expected master-logo path is `brand-assets/tropisip-logo-master.webp`. The directory currently contains its asset instructions, but the original binary logo file still needs to be uploaded unchanged. Do not recreate or substitute it.

---

## Table of Contents

- [Project at a Glance](#project-at-a-glance)
- [Brand Foundation](#brand-foundation)
- [Marketing Objectives](#marketing-objectives)
- [Content Pillars](#content-pillars)
- [Product Information and Accuracy](#product-information-and-accuracy)
- [End-to-End Operating Workflow](#end-to-end-operating-workflow)
- [System and Tool Architecture](#system-and-tool-architecture)
- [Platform Guidance](#platform-guidance)
- [Content Status Model](#content-status-model)
- [Quality Control and Owner Approval](#quality-control-and-owner-approval)
- [Repository Structure](#repository-structure)
- [Security and Public Repository Rules](#security-and-public-repository-rules)
- [How to Work with This Repository](#how-to-work-with-this-repository)
- [Detailed References](#detailed-references)

---

## Project at a Glance

TROPISIP's promotion workflow brings together five areas of work:

1. **Content strategy:** define the business objective, product, audience, platform, content pillar, format, and brief.
2. **Creative production:** develop platform-ready visuals while preserving the original brand assets.
3. **Copywriting:** write a distinct hook, message, accurate product information, call to action, and relevant hashtags for each platform.
4. **Content operations:** archive working assets in Dropbox and prepare eligible social content as Buffer drafts.
5. **Quality control and approval:** verify every important detail and present the final preview to the owner before scheduling or publishing.

The project combines the roles of Content Strategist, Graphic Designer, Copywriter, Social Media Manager, and Marketing Automation Operator.

The audiences previously identified for the brand are students, university students, workers, and young families. These are working audience references, not a substitute for validating the actual customer base through location and transaction data.

## Brand Foundation

| Element | Current working reference |
|---|---|
| Brand name | TROPISIP |
| Slogan seen on the brand material | GOOD JUICE. GOOD VIBES. |
| Visual direction | Dark green, cream, and fruit colors |
| Brand character | Fresh, natural, cheerful, tropical |
| Packaging reference | Transparent plastic cup with the Tropisip logo |
| Previously identified audiences | Students, university students, workers, and young families |

The descriptions above summarize the brand references currently available in this project. Exact logo colors, ornaments, proportions, composition, and slogan placement must always follow the original master file, not an approximation in written documentation.

### Mandatory logo handling

The approved source is the original user-provided file:

- Original filename: `signal-2026-11-28-001903.webp`
- Expected repository path: `brand-assets/tropisip-logo-master.webp`

The master logo must be placed in final designs as a separate, original image asset.

**Never:**
- Ask an image generator to write, draw, imitate, trace, or reconstruct the logo.
- Change the spelling, colors, proportions, ornaments, composition, or slogan.
- Crop the logo or cover any part of it.
- Replace it with a generic or AI-generated logo.

AI-generated backgrounds, illustrations, conceptual product imagery, and decorative elements may be used. The original logo must then be composited as its own layer without altering the source. Compare the final result directly with the master before approval. If the master file is missing or unsuitable, stop finalization and request the original file.

## Marketing Objectives

Promotional work should support the business, not just generate views. Prioritize:

- First purchases and completed transactions.
- Repeat purchases and customer retention.
- Contribution margin and cash flow.
- Clear product and menu awareness.
- Useful engagement with the local audience.

Do not treat revenue as profit. Consider cost of goods sold and contribution margin before recommending a price promotion or discount. Do not claim a campaign improved sales or profitability without relevant evidence.

## Content Pillars

The current content framework has five pillars:

| Pillar | Intended role |
|---|---|
| Everyday humor | Encourage comments, shares, and relatable brand interactions. |
| Tempting product photography | Make the product visually appealing and stimulate purchase interest. |
| Menu and pricing | Help customers understand the menu and make a purchase decision. |
| Preparation videos | Show the process and build familiarity and trust. |
| Polls and interactions | Invite audience participation and learn about preferences. |

A content brief should select one primary objective and one main pillar. A post may support more than one pillar, but it should still have one clear message and one primary call to action.

## Product Information and Accuracy

The file `references/product-catalog.md` contains historical observations from previously reviewed material. **It is not confirmation of current prices or current availability.**

Before product information appears in public-facing content, verify the latest official information for the specific item:

- Product or variant name.
- Available size.
- Current price.
- Ingredients or composition, when relevant.
- Availability.
- Promotion terms and validity dates, when relevant.

Never invent or assume ingredients, recipes, quantities, fruit yield, product availability, discounts, health benefits, or nutrition claims. When information is missing, mark it as **Needs Owner Confirmation** and leave it out of public-facing copy until confirmed.

Do not describe a product as a bestseller without sales evidence. Do not make health or nutrition claims without appropriate substantiation.

## End-to-End Operating Workflow

The workflow begins with a business objective and ends only after owner approval and a confirmed publishing action.

```mermaid
flowchart TD
    A["Business objective and content idea"] --> B["Content brief"]
    B --> C["Brief approved"]
    C --> D["Creative and copy production"]
    D --> E["Quality control"]
    E --> F{"Passes QC?"}
    F -- "No" --> G["Revise creative or copy"]
    G --> E
    F -- "Yes" --> H["Archive working assets in Dropbox"]
    H --> I{"Does the post need media?"}
    I -- "No: text-only format supported" --> L["Prepare Buffer draft"]
    I -- "Yes" --> J["Prepare stable public direct-download media URL"]
    J --> K{"URL verified and suitable?"}
    K -- "No" --> X["Blocked: resolve media hosting"]
    K -- "Yes" --> L
    L --> M["Verify Buffer draft ID, status, channel, and attached assets"]
    M --> N["Present preview and caption to owner"]
    N --> O{"Explicit owner approval?"}
    O -- "No" --> P["Hold as draft or revise"]
    O -- "Yes" --> Q["Schedule or publish as instructed"]
    Q --> R["Verify final Buffer status"]
```

### Operating stages

1. **Planning:** identify the objective, product, audience, platform, pillar, format, and brief.
2. **Creative:** produce the visual using the approved brand direction and original logo master.
3. **Copywriting:** prepare platform-specific copy with an accurate message and CTA.
4. **Storage:** archive assets in the campaign folder structure in Dropbox; verify the stored file and metadata.
5. **Media hosting:** when Buffer needs a media asset, provide a stable public direct-download URL that is accessible without login and does not expire.
6. **Buffer:** check connected channels, create a draft, and verify the returned post ID, status, channel, and attached assets.
7. **Quality control:** check brand, product facts, copy, visual, rights, file, URL, format, and metadata.
8. **Owner approval:** show the preview and platform-specific captions. Wait for explicit approval before scheduling or publishing.
9. **Final verification:** only report scheduled or published after Buffer confirms the resulting status.

## System and Tool Architecture

Each tool has a distinct responsibility. A file being stored in Dropbox does not automatically mean it is ready to be attached to Buffer.

```mermaid
flowchart LR
    GH["GitHub\nDocumentation and version control"]
    DB["Dropbox\nWorking archive and master storage"]
    HOST["Approved hosting or CDN\nStable public media URL"]
    BUF["Buffer\nSocial drafts and publishing workflow"]
    OWNER["Owner\nReview and explicit approval"]

    GH -. "Safe public documentation and assets" .-> DB
    DB -- "Final media file" --> HOST
    HOST -- "Verified direct-download URL" --> BUF
    GH -. "Workflow and quality rules" .-> BUF
    BUF -- "Preview, caption, and draft details" --> OWNER
    OWNER -- "Approval or revision request" --> BUF
```

### Tool responsibilities

| Tool | Responsibility | Important boundary |
|---|---|---|
| GitHub | Store documentation, workflow modules, and assets suitable for a public repository. | Do not commit secrets, private customer data, or unapproved internal materials. |
| Dropbox | Archive working assets and maintain the brand's master files. | Preview links and temporary single-use download links are not suitable Buffer media URLs. |
| Approved hosting/CDN | Provide stable, public, direct-download media URLs when required by Buffer. | Use only a hosting destination approved by the owner. |
| Buffer | Create social media drafts and manage scheduling/publishing after approval. | A successful draft response is required before claiming a draft exists. |
| Owner | Review creative, copy, product facts, and publishing decisions. | Scheduling and publication require explicit approval. |

### Dropbox and Buffer URL rule

The currently available Dropbox connector can create temporary `download_link` URLs that are single-use and expire after 60–900 seconds. Its first HTTP request consumes the link. Dropbox shared preview links are not direct media URLs, and the available shared-link operation creates private view-only links rather than public, anyone-with-the-link links.

Therefore:

- Do not pass Dropbox preview links to Buffer as media URLs.
- Do not use temporary, single-use, or expiring Dropbox download links for Buffer.
- Do not test a single-use URL with HEAD, preview, or another preliminary request.
- Use a stable public direct-download URL from a hosting/CDN approved by the owner.
- If no suitable URL is available, mark the media workflow as **Blocked**. Do not invent a URL or claim media has been attached.
- A text-only Threads draft may still be prepared when the channel and format support it.

Dropbox remains the working archive even when a separate host is needed for Buffer media delivery.

## Platform Guidance

Content and metadata must match the destination platform. Do not copy one caption unchanged across all channels.

| Platform | Format guidance | Operational notes |
|---|---|---|
| Instagram | Feed/carousel images; Reels video. | Feed content requires an image or video and the appropriate Buffer type metadata. Keep carousel slide dimensions and sequence consistent. |
| TikTok | Video content or another media type supported by the connected channel and current Buffer workflow. | Do not treat a cover image as a complete video. Confirm the actual media and channel requirements. |
| Threads | Text-only posts or supported image/video media. | Use conversational writing and a clear invitation to respond. Media is optional for text-only posts. |

For each platform, prepare the hook, caption, CTA, hashtags, and media format specifically for that channel. Confirm the current connected-channel capabilities before creating the draft.

## Content Status Model

Use the following status sequence. Move a content item forward only when the relevant system response or owner confirmation provides evidence.

```mermaid
stateDiagram-v2
    [*] --> Idea
    Idea --> BriefApproved: Brief approved
    BriefApproved --> CreativeInProgress
    CreativeInProgress --> CreativeReady: Creative and copy complete
    CreativeReady --> MediaUploaded: Dropbox confirms upload
    MediaUploaded --> URLVerified: Stable media URL verified
    URLVerified --> BufferDraftCreated: Buffer confirms draft
    BufferDraftCreated --> PendingApproval: Preview sent to owner
    PendingApproval --> Approved: Explicit owner approval
    PendingApproval --> CreativeInProgress: Changes requested
    Approved --> ScheduledPublished: Buffer confirms schedule or publication
    MediaUploaded --> Blocked: Suitable media URL unavailable
    Blocked --> URLVerified: Hosting resolved and URL verified
    ScheduledPublished --> [*]
```

For content that does not require media, such as a supported text-only Threads post, document the media step as **Not Required** rather than claiming a media upload or URL verification took place.

### Evidence required for status changes

| Status claim | Evidence required |
|---|---|
| Media Uploaded | Dropbox confirms the uploaded file, path, and completion status. |
| URL Verified | The stable direct-download URL has been tested using a method that does not consume a single-use link. |
| Buffer Draft Created | Buffer returns a successful draft response with a post ID and draft status. |
| Approved | The owner explicitly approves the content. |
| Scheduled/Published | Buffer confirms the scheduled or published status. |

## Quality Control and Owner Approval

Every final creative should pass the following checks before it is presented for approval.

### Brand and creative
- Original logo master used as a separate asset layer.
- Logo spelling, colors, proportions, ornaments, slogan, and composition preserved.
- Logo not cropped or covered; safe space and legibility maintained.
- Visual matches the caption and intended product.
- Text is readable on a phone.
- Platform dimensions, aspect ratio, and media type are correct.
- Conceptual AI imagery is not presented as an actual product photograph.

### Product and commercial accuracy
- Product name, size, price, ingredients, availability, and promotions verified.
- Historical catalog notes are not treated as current prices.
- No unsupported health, nutrition, or product claims.
- Promotion economics consider cost of goods sold and contribution margin where data is available.

### Media, rights, and Buffer
- Correct final file used and file is not damaged.
- Asset usage rights checked.
- Media URL is stable, public, direct-download, and non-expiring.
- Correct connected channel and platform metadata selected.
- Buffer response confirms draft ID, status, channel, and attached media.
- No schedule or publication action taken before approval.

Use one of three QC outcomes:

- **Pass:** ready to present for owner approval.
- **Needs Revision:** specific corrections are required.
- **Blocked:** a prerequisite such as the original logo, verified product information, asset rights, or suitable media URL is missing.

The owner should receive the preview, platform-specific caption, product details that have been verified, media reference, and Buffer draft ID/status. Do not schedule or publish until approval is explicit.

## Repository Structure

```text
Tropisip/
├── README.md
├── PROJECT_INSTRUCTIONS.md
├── GITHUB_SETUP.md
├── LICENSE
├── .gitignore
├── brand-assets/
│   └── README.md
│   ├── tropisip-logo-master.webp       # expected original binary asset; upload pending
├── references/
│   ├── brand-guidelines.md
│   ├── content-pillars.md
│   └── product-catalog.md
├── skills/
│   ├── product-marketing/
│   │   └── SKILL.md
│   ├── content-strategy/
│   │   └── SKILL.md
│   ├── copywriting/
│   │   └── SKILL.md
│   ├── image-creation/
│   │   └── SKILL.md
│   ├── social-media/
│   │   └── SKILL.md
│   ├── cloud-storage/
│   │   └── SKILL.md
│   ├── buffer-integration/
│   │   └── SKILL.md
│   └── quality-control/
│       └── SKILL.md
├── campaigns/
│   └── README.md
├── media/
│   └── README.md
└── buffer/
    └── draft-log-template.md
```

Only add campaign or media files to this public repository when they are approved for public sharing and their usage rights have been checked. Keep private working files and operational details in the appropriate private storage.

## Security and Public Repository Rules

This repository is public. Never commit:

- Passwords, API keys, access tokens, or private credentials.
- Customer records, personal phone numbers, addresses, or other personal data.
- Internal financial records, cost sheets, or confidential business documents.
- Unapproved campaign drafts or non-public creative work.
- Temporary signed URLs or private download links.
- Third-party images, videos, fonts, or other assets whose usage rights have not been confirmed.

Use environment variables or an approved secret manager for credentials. Do not place secrets in Markdown examples, commit messages, issue comments, or logs.

## How to Work with This Repository

1. Read this README and `PROJECT_INSTRUCTIONS.md` before starting a new campaign.
2. Open the relevant skill module under `skills/` for the work being performed.
3. Check `references/` for brand, content, and product context.
4. Confirm any time-sensitive product facts with the owner or the latest official catalog.
5. Keep public repository content limited to approved, non-sensitive information.
6. Record operational progress accurately. Never claim an upload, URL verification, Buffer draft, approval, schedule, or publication without evidence.
7. Obtain the owner's explicit approval before scheduling or publishing any social content.

## Detailed References

- [Project Instructions](PROJECT_INSTRUCTIONS.md)
- [Brand Guidelines](references/brand-guidelines.md)
- [Content Pillars](references/content-pillars.md)
- [Historical Product Catalog Notes](references/product-catalog.md)
- [Product Marketing Skill](skills/product-marketing/SKILL.md)
- [Content Strategy Skill](skills/content-strategy/SKILL.md)
- [Copywriting Skill](skills/copywriting/SKILL.md)
- [Image Creation Skill](skills/image-creation/SKILL.md)
- [Social Media Operations Skill](skills/social-media/SKILL.md)
- [Cloud Storage Skill](skills/cloud-storage/SKILL.md)
- [Buffer Integration Skill](skills/buffer-integration/SKILL.md)
- [Quality Control Skill](skills/quality-control/SKILL.md)

---

**TROPISIP — GOOD JUICE. GOOD VIBES.**
