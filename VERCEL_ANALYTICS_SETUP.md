# Getting started with Vercel Web Analytics

This guide will help you get started with using Vercel Web Analytics on the T9 OS project, showing you how to enable it, add the package to your project, deploy your app to Vercel, and view your data in the dashboard.

## Prerequisites

- A Vercel account. If you don't have one, you can [sign up for free](https://vercel.com/signup).
- A Vercel project. If you don't have one, you can [create a new project](https://vercel.com/new).
- The Vercel CLI installed. If you don't have it, you can install it using the following command:

```bash
# Using pnpm
pnpm i vercel

# Using yarn
yarn i vercel

# Using npm
npm i vercel

# Using bun
bun i vercel
```

## Enable Web Analytics in Vercel

On the [Vercel dashboard](/dashboard), select your Project and then click the **Analytics** tab and click **Enable** from the dialog.

> **💡 Note:** Enabling Web Analytics will add new routes (scoped at `/_vercel/insights/*`) after your next deployment.

## Implementation for T9 OS (Plain HTML)

Since T9 OS is a plain HTML project, you can add the following script tags to your `.html` files:

### Add the `script` tags to your site

For plain HTML sites, add the following scripts to your `.html` files:

```html
<script>
  window.va = window.va || function () { (window.vaq = window.vaq || []).push(arguments); };
</script>
<script defer src="/_vercel/insights/script.js"></script>
```

**💡 Note:** When using the HTML implementation, there is no need to install the `@vercel/analytics` package. However, there is no route support.

These scripts should be added:
- In the `<head>` section or at the end of the `<body>` tag
- To any HTML file you want to track (typically at least `index.html`)
- Before any other analytics or tracking scripts

### Where to Add

Add these scripts to key files in your T9 OS project:
- `index.html` - Main entry point
- Other main landing pages you want to track

## Deploy your app to Vercel

Deploy your app using the following command:

```bash
vercel deploy
```

If you haven't already, we also recommend [connecting your project's Git repository](/docs/git#deploying-a-git-repository), which will enable Vercel to deploy your latest commits to main without terminal commands.

Once your app is deployed, it will start tracking visitors and page views.

> **💡 Note:** If everything is set up properly, you should be able to see a Fetch/XHR request in your browser's Network tab from `/_vercel/insights/view` when you visit any page.

## View your data in the dashboard

Once your app is deployed, and users have visited your site, you can view your data in the dashboard.

To do so, go to your [dashboard](/dashboard), select your project, and click the **Analytics** tab.

After a few days of visitors, you'll be able to start exploring your data by viewing and filtering the panels.

Users on Pro and Enterprise plans can also add custom events to their data to track user interactions such as button clicks, form submissions, or purchases.

## Summary

Vercel Web Analytics is now set up for the T9 OS project. The analytics tracking script will:
- Automatically track page views
- Monitor visitor behavior
- Provide insights in the Vercel dashboard
- Require no manual event tracking (for basic page view analytics)

For more information about Vercel Web Analytics, visit:
- [Vercel Analytics Package Documentation](/docs/analytics/package)
- [Custom Events](/docs/analytics/custom-events)
- [Data Filtering](/docs/analytics/filtering)
- [Privacy and Compliance](/docs/analytics/privacy-policy)
- [Pricing and Limits](/docs/analytics/limits-and-pricing)
