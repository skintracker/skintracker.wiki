# RFC Template

**RFC ID:** 0002

**Feature Name:** Skin Endpoints

**Type:** Feature, API Spec

**Start Date:** 2023-10-12

**Author:** [@jacksonsalopek](https://github.com/jacksonsalopek)

**Related components:** @skintracker/api

**JIRA issues:** N/A

## Summary

To support the main feature of Skintracker, which is tracking skin prices, we need to have available endpoints that can be called from client-web to show relevant skin data. In this version of Skintracker, we don't need to have a drastic amount of endpoints as we don't want to totally clone [csgoskins.gg](https://csgoskins.gg). We really only need to support 2 use cases:

* Getting the minimum price(s) of a given skin across markets
* Getting the details of a given skin

## Motivation

This RFC directly supports our core use case of showing skin prices as well as skin details (which can be extended at a later time).

## Detailed design

```ts
const SKIN_ENDPOINTS = [
  {
    method: "POST",
    url: "/skin/prices",
    body: {
      item: string, // i.e. AK-47
      name: string, // i.e. Aquamarine Revenge
      exterior: string, // i.e. FN | MW | FT | WW | BS
      category: string, // i.e. Normal | Souvenir | StatTrak
    },
    response: {
      [market: string]: {
        price: string // "25.00"
        url: string // clickthrough url to market
      }
    },
  },
  {
    method: "POST"
    url: "/skin/details",
    body: {
      item: string, // i.e. AK-47
      name: string, // i.e. Aquamarine Revenge
      exterior: string, // i.e. FN | MW | FT | WW | BS
      category: string, // i.e. Normal | Souvenir | StatTrak
    },
    response: {
      img_url: string,
    },
  },
]
```

## Drawbacks

This design will need to be updated to include headers. We'll want to ensure the user is authenticated via Steam API prior to issuing JWT, then use the JWT to auth.

## Alternatives

The previous iteration used a mechanism where a user would have a search query string and hit `/skin/search` with the query. They would be returned a hash of the skin they're looking for. Then, the hash was used to query for the prices of a given skin without needing to provide a payload. This is inefficient, as it relies on 2 network requests rather than the proposed design.

## Unresolved questions

* Authentication?
