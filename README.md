# JSON-LD Schema Manager — Blazor add-on

Adds the JSON-LD Schema Manager renderer to a Blazor rendering host built on the PINGWorks SitecoreAI Blazor
SDK.

JSON-LD Schema Manager (JLSM) compiles each graph onto the datasource of a `JSON-LD` rendering and places that
rendering on pages through a partial design, in the `jlsm-jsonld` placeholder. Your page templates render
that placeholder. The `JSON-LD` component in the `JLSM.JsonLd.Blazor` package binds to the rendering by name
and fills its document in, and the `JsonLdScript` component writes every document on the page as one
`<script type="application/ld+json">` in the **head**, server-side, in the raw HTML.

The Blazor SDK differs from the Content SDK heads in Sitecore's
[`xmcloud-starter-js`](https://github.com/Sitecore/xmcloud-starter-js): the renderer is a NuGet
package rather than copied files, and components register themselves by attribute, so there is no component
map to edit.

## What is in this repository

`snippets/` holds the edits a host needs. `JLSM.JsonLd.Blazor` bundles the `JLSM.JsonLd.Core` engine inside
it.

> **The package is not on nuget.org yet.** It depends on `PINGWorks.SitecoreAI.BlazorSDK`, which is not
> published there either, so it will be released once the SDK is. Until then, ask PING Works for access to
> the package.

## 1. Add the placeholder and the script

Render a placeholder with the key `jlsm-jsonld` in every page template (the Razor components that inherit
`SitecoreTemplate`), before the header (`snippets/PageTemplate.razor.snippet`). The key is chosen when JLSM
is set up, `jlsm-jsonld` unless you chose another, and JLSM's Developer screen shows it and can change it.
Use the same key here, and change it here too if you change it there.

```razor
<ScPlaceholder Name="jlsm-jsonld" />

<header>…</header>
<main>…</main>
<footer>…</footer>
```

In the Pages editor the `{ } JSON-LD` chip shows above the header, where authors see it.

Then place the script once in the layout that renders `@Body`, inside the section your `App.razor` renders
in `<head>` (`snippets/MainLayout.razor.snippet`):

```razor
<SectionContent SectionName="HeadLayout">
	@* … the layout's existing links and scripts … *@
	<JsonLdScript />
</SectionContent>

@Body
```

- **Use the layout's existing block.** If the layout already has a `SectionContent` for that section, add
  `<JsonLdScript />` inside it. Blazor shows only the last `SectionContent` rendered for a section, so a
  second block replaces the first, and the layout's links disappear from `<head>`.
- **Match an outlet.** The section name must match a `<SectionOutlet SectionName="…" />` in the `<head>` of
  `App.razor`. If there is none, add `<SectionOutlet SectionName="HeadLayout" />` there; without an outlet
  the script is not rendered.
- The `JSON-LD` renderings in the placeholder add their documents to the page, and `JsonLdScript` re-renders
  as they do, so it writes them all wherever it sits in the layout.

## 2. Add the package

1. Let restore find the package on the PING Works feed. It is the feed your host already restores
   `PINGWorks.SitecoreAI.BlazorSDK` from, with the same access token, so it needs no new source. If your
   `nuget.config` has a `packageSourceMapping`, add `<package pattern="JLSM.*" />` to that feed's
   `packageSource`, beside `PINGWorks.*` (`snippets/nuget.config.snippet`; your key may be named other than
   `VSTS`). Without it, restore looks for the package only on nuget.org and fails with NU1101.

2. Add the package to the rendering host (`snippets/YourHeadProject.csproj.snippet`):

   ```
   dotnet add package JLSM.JsonLd.Blazor
   ```

   It needs `PINGWorks.SitecoreAI.BlazorSDK` 1.15.0 or later; a host on an older SDK fails restore with
   NU1605 until it moves up.

3. Register it in `Program.cs` (`snippets/Program.cs.snippet`):

   ```csharp
   using JLSM.JsonLd;

   builder.Services.AddJsonLd();
   ```

4. Add `@using JLSM.JsonLd` to `_Imports.razor` (`snippets/_Imports.razor.snippet`).

## 3. No component map

There is nothing to map: the package's `JsonLd` component carries `[SitecoreComponent( "JSON-LD" )]`, which
binds it to the rendering's component name.

## 4. The rendering in Sitecore

JLSM's Plugin Setup already creates and registers everything Sitecore needs. There is nothing to add by hand:

| Item | Path |
|---|---|
| The `JSON-LD` rendering (Json Rendering, component name `JSON-LD`) | `/sitecore/layout/Renderings/Feature/JSON-LD/JSON-LD` |
| The placeholder settings for the key, allowing only the `JSON-LD` rendering | `/sitecore/layout/Placeholder Settings/Feature/JSON-LD/JSON-LD`, or `…/Feature/JSON-LD/<your key>` for a key other than `jlsm-jsonld` |
| The key in the Headless Layout's Layout Service Placeholders, so every page returns it | `/sitecore/layout/Layouts/Foundation/JSS Experience Accelerator/Presentation/JSS Layout` |

Publish the layout and the placeholder settings folder after Plugin Setup runs. On a tenant without the
Headless Layout, Plugin Setup asks you to add the key to your own layout's placeholders.

> **Do not rename the rendering or change its Component Name.** The package binds to the name `JSON-LD`.
> Under any other name the rendering has no component and the page emits no JSON-LD.

## Page dates

The page's created and updated dates are the one thing the layout does not carry, so the host reads them
from Experience Edge, once per page, held five minutes. It uses the Sitecore SDK's
`SitecoreSettings:EdgeContextId`, or `JsonLd:Head:ContextId` when that is set
(`snippets/appsettings.json.snippet`). A read that fails or takes more than two seconds leaves the dates out
and the rest of the document is emitted.

We're working on a mechanism to avoid this round-trip in an upcoming version. Today, the extra round-trip
is only executed if your schema includes the `♣page:created` or `♣page:updated` tokens. We advise avoiding use
of the `♣page:created` token in particular for the time being.

## Editing mode

In the Pages editor the `JSON-LD` component shows an inline `{ } JSON-LD` chip and the page emits no script.

## Streaming rendering

The script is in the raw HTML because the host renders pages statically: Blazor sends the response once every
component, including the `JSON-LD` components and their date read, has finished. A page or layout marked
`[StreamRendering]` sends its first chunk before they finish, and the script arrives in a later chunk that
Blazor's JavaScript applies, so crawlers that read only the raw HTML miss it. Leave streaming rendering off on
pages that carry JSON-LD.

## Contract

This package reads contracts **2** and **3**. A graph for pages is on contract 2: the datasource carries
`jsonTemplate`, `references`, `jlsmSiteRoot`, `jlsmDefaultLanguage` and `jlsmContract`. A graph that describes
a component is on contract 3 and also carries `jlsmComponent`; it publishes only on pages that place that
component, once or once per placement. A datasource on any other contract is logged once at warning level
and emits nothing. Upgrade the app, rebuild every graph, then upgrade the package.

Some features kept contract 2, so an older package does not warn: it leaves the property out, or publishes it
as before. If any of these is missing from your page, use 1.4.0 or later.

- A list that repeats over the items a page field selects, such as an Article's `about` bound to its tags, or
  over the items of a component on the page. It needs the datasource's `jlsmRepeats` field, which a graph
  carries only when it has such a list. 1.0.0 leaves these lists out.
- A page field bound to a Number, Boolean, Date or Duration property. An older package leaves every such
  property out.
- An entry of a repeated list whose required value is empty. 1.3.0 leaves the entry out; an older package
  publishes it without that value.
- A graph that describes a component. An older package does not know contract 3 and publishes nothing for it.
- An entry of a repeated list that publishes its item's URL or its position, or builds its `@id` from the item,
  a value published as plain text, and an object pointing at the item a page field selects. 1.4.0 publishes
  them; an older package leaves them out.

1.5.0 rewords the notes an author sees in Pages when a graph gives a page no entry. It adds no property to
what a page publishes.

1.6.0 changes nothing a page publishes. It moves the rule for comparing Sitecore item ids into the package,
so the head and JSON-LD Schema Manager read one id the same way however it is spelt.

## Checking it

On a published page, view the source: there should be exactly one `application/ld+json` script, in the
`<head>`, with `data-source` naming JSON-LD Schema Manager.

## Licence

This repository and the `JLSM.JsonLd.*` packages are MIT; see `LICENSE`. `PINGWorks.SitecoreAI.BlazorSDK` is
proprietary and is not part of this repository.
