# DotEnv Blog - AI Assistant Context

This repository contains the blog content for the DotEnv platform.

## Repository Purpose
- Store blog posts in Markdown format with frontmatter
- Organize posts by year and publication status
- Manage author profiles and blog assets
- Sync automatically with the DotEnv platform admin interface

## Structure
- `posts/` - Published blog posts organized by year
- `posts/drafts/` - Draft posts not yet published  
- `images/` - Blog post images organized by year/month
- `authors/` - Author profiles in JSON format

## Workflow
1. Posts can be created/edited via the admin interface or directly in Git
2. Changes sync automatically between Git and the platform database
3. Images are automatically optimized when uploaded through admin
4. Commit messages are auto-generated for admin changes using LLM

## Important Notes
- All posts must have valid frontmatter (see README.md for format)
- Images should be organized in year/month folders
- The platform handles markdown parsing and HTML rendering
- This repo works in tandem with the web app's blog system