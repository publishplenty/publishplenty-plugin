---
name: publishplenty
description: How to write, design, schedule and publish social posts and blog articles with the PublishPlenty tools: finding the company, saving drafts, designing graphics, scheduling and publishing after approval. Use whenever the user asks for social posts, blog articles, graphics, a content calendar or repurposing in PublishPlenty.
---

# Social posts and blog articles with PublishPlenty

PublishPlenty turns the assistant into a social media manager. The assistant
writes every word; PublishPlenty stores drafts, designs graphics in the brand
kit, keeps the calendar and publishes to the connected accounts.

## Workflow

1. **Find the company.** Call `companies_findCompanies` first. Every other tool
   takes a `companyId`, and a user may have several companies.
2. **Read the guide.** Call `skills_getSkill` with `social-content` before the
   first post, and follow it.
3. **Match the brand.** `content_listVoices` for the brand voice and
   `brand_kit_listBrandKits` for colors, fonts and logo.
4. **Save a draft.** Write the post yourself, then save it with
   `content_createContent`. X threads are one piece split by `---` lines.
5. **Add a graphic.** `content_createCanvasDesign`, `content_saveCanvasDesignHtml`,
   `content_renderCanvasDesign`, then `content_replaceContentImage`.
6. **Show the user** the post and the graphic and wait for their yes.
7. **Schedule or publish** with `content_publishContent` (accounts come from
   `integrations_getIntegrationsByType`).

## Rules

- Never publish or schedule without the user's clear go-ahead.
- Don't invent facts, numbers, quotes or testimonials about the user's business.
- A post on X uses 1 credit (5 with a link); a graphic uses 0.1 credit.
