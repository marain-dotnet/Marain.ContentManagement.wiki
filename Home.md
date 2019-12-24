# About

Marain.ContentManagement is a platform on which CMS-based solutions can be built. It offers a set of core features common to content management systems without prescribing how they should be used. Consumers can therefore make their own decisions about aspects such as workflows, how content types and content are structured and so on.

# Overview

The core CMS components are split into two layers. These can be used within an application to provide basic content management functionality, or alternatively they can be used as the basis of a fully fledged CMS solution.

[Conceptual architecture](https://endjincdn.blob.core.windows.net/wiki-assets/marain/contentmanagement/cms-architecture.png)

## Level 0 - Core APIs

The lowest layer of the components includes three fundamental APIs

### Immutable Content API

### Content State API

### Rendering API

## Level 1 - Workflow

The next layer adds workflow capabilities to the core APIs via integration with Marain.Workflow. When taken together, this provides us with a basic headless CMS, although it does not impose any constraints in how content items are used and related, or on the specific workflow being used; this is provided and managed by the Marain.Workflow API.

## Level 2 - CMS products

The final layer (which does not form part of this repository) is where a more opinionated CMS platform can be constructed by imposing a set of constraints on how content is structured and managed. For example, if used to CMS products such as Contentful or N2, a product defines a specific class of content called something like "Content Type" or "Data Type" which impose a structure on other content items, and relate those items with another specific class of content called "Templates". Under the covers these are all just content; it is at this level that we impose specific rules and workflows around each of these things.
