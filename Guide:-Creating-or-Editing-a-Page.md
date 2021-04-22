# Quick Start Instructions

1. Go to your [Airtable dashboard](https://airtable.com/) and select the `website` database, which has already been set up for you.
1. When managing multiple pages, using the `List` view is recommended.
1. When making heaver edits to a single page, using the `Gallery` view is recommended.

# Detailed Instructions

In addition to the Quick Start instructions, here are some additional details to help you set up your clan website successfully.

## `WebPages` table

Most of the time, you will be in the `WebPages` table.

### `List` view

In the `List` view, the fields that you can edit are:

- `title` - The human-readable title for this page
- `slug` - The slug, URL path, or symbol for the page
- `content` - The content of the webpage, formatted as [Markdown](https://www.markdownguide.org/basic-syntax/)
- `parent` - the slug of the page this page should be nested under -- not currently supported
- `is_public` - whether this page is visible on the public website, or is a members-only page
- `order` - an integer that specifies the ordering of the pages. Alternatively, just drag/drop the rows to reorder them
- `attachments` - the first image attachment is used as the hero or header image for that page
- `created_at` - the date and time this page was created, an automatically populated field
- `updated_at` the date and time this page was last updated, an automatically populated field

### `Gallery` view

The `Gallery` view is like the storyboard for your website, to help you see all of your pages at a glance, the header image, and a preview of the content. Click on one of the items to bring up the editor, where you will have larger-sized input fields to edit the content.

When you are done editing, simply click out of the edit box.

## `SiteMeta` table

The `SiteMeta` table currently is a table that stores additional configuration options for your website.

Currently, there is only one row, named `settings`, and one column, `theme`, which sets a color theme for your website.

The available themes are:

- `default`
- `dark-inferno`
- `dark-forest`
- `dark-steel-blue`
- `dark-bronze`
- `dark-amethyst`
