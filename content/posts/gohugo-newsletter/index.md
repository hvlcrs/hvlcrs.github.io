---
title: "Adding a Newsletter to a Hugo Blog"
description: "How I connected a static Hugo site to Mailchimp with an RSS feed, a signup form, and a reusable Hugo partial."
date: 2025-05-20
tags: ["blog", "dev"]
---

When I rebuilt my blog, ownership was the priority. I chose GitHub and Hugo to keep my content in Markdown and under version control.

Static sites have one obvious gap: how do you manage a subscriber list without a database? Some readers were missing new posts because they did not look at RSS feeds by hand. An automated newsletter covered that gap.

## Use Hugo's RSS feed

Hugo generates an `index.xml` file by default, so it already provides a machine-readable list of new content. I used Mailchimp's RSS-to-Email feature instead of building a backend. It checks the feed, finds new entries, and starts a campaign.

I chose [Mailchimp](https://mailchimp.com/) because its free tier is enough for a personal technical blog. There is little documentation for this specific setup, so I wrote down the steps below.

## Set up the email campaign

Mailchimp provides pre-made email templates that you can adapt to match your blog. I picked one and changed the styling.

![emailtemplate](./gohugo-newsletter-0.webp)

Next, build the signup form. Mailchimp, MailerLite, and Brevo provide drag-and-drop builders with prebuilt components, which is enough for a simple form.

![form](./gohugo-newsletter-1.webp)

When the form looks right, copy the generated CSS and HTML. You will need both for the blog.

![htmlembed](./gohugo-newsletter-2.webp)

In Mailchimp, open "Campaigns" and create a new campaign. Fill in the campaign details and set the RSS URL to your Hugo feed. Hugo places it in the site root by default, such as `https://havel.my.id/index.xml`.

![rssurl](./gohugo-newsletter-3.webp)

## Add the signup form to Hugo

Hugo allows [template customization](https://gohugo.io/hugo-modules/theme-components/) through partial overrides.

- Create `layouts/partials` if it does not exist.
- Add a file named `newsletter.html`.
- Paste the CSS and HTML from Mailchimp.

If the browser blocks the hosted CSS, copy the CSS into the partial as well.

I wanted the form to appear on every blog post, so I overrode the single-page template.

- Create `layouts/_default` if it does not exist.
- Add `single.html`. In newer Hugo versions, the file may be named `single._extend.html`.
- Copy the theme's corresponding template into the new file.

![dirstructure](./gohugo-newsletter-4.webp)

To make the form easy to turn off, I added a Hugo parameter.

```toml
    [mailchimp]
        newsletter = true
```

Then render the partial inside the single-page template.

```html
    {{ partial "series/series-closed.html" . }}
    {{ partial "sharing-links.html" . }}
    {{ partial "related.html" . }}  

    {{ if .Site.Params.mailchimp.newsletter | default false }}
        {{ partial "newsletter.html" . }}
    {{ end }}
```

I placed it after the related links. It can go anywhere else that works for your layout. The form appears whenever `newsletter.html` is included and the parameter is true. The site stays static, but readers can still subscribe.
