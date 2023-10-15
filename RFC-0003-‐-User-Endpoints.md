# RFC Template

**RFC ID:** 0003

**Feature Name:** User Endpoints

**Type:** Feature, API Spec

**Start Date:** 2023-10-13

**Author:** [@nazhang8888](https://github.com/nazhang8888)

**Related components:** @skintracker/api

## Summary

These endpoints aim to enable CS2 players to effortlessly manage lists of specific skins and their lowest prices. Users can see an aggregate view of watched skins at their lowest price, enhancing their overall trading experience.

## Motivation

By implementing user endpoints, the project empowers players to efficiently manage their tracked skins, making it easier to stay organized and informed about their anticipated trades. These features enhance user engagement, foster community interactions, and offer a more immersive gaming experience, all while catering to the growing interest in skin trading within the CS2 community.

## Detailed design

```ts
const USER_ENDPOINTS = [
    {
      method: "GET",
      URL:"/user/:id/tracking",
      body: {
        uuid: string, // 128bit values cryptographically generated universally unique identifier.
        steamid: string, // 64bit SteamID of the user.
      },
      response:{
        [tracking: string]: TrackedSkin[] // i.e. "list name": "tracked items array"
      },
    },
    {
      method: "POST",
      URL:"/user/:id/tracking",
      body: {
        const USER_ENDPOINTS = [
    {
      method: "GET",
      URL:"/user/:id/tracking",
      body: {
        uuid: string, // 128bit values cryptographically generated universally unique identifier.
        steamid: string, // 64bit SteamID of the user.
      },
      response:{
        [tracking: string]: TrackedSkin[] // i.e. "list name": "tracked items array"
      },
    },
    {
      method: "POST",
      URL:"/user/:id/tracking",
      body: {
        const USER_ENDPOINTS = [
    {
      method: "GET",
      URL:"/user/:id/tracking",
      body: {
        uuid: string, // 128bit values cryptographically generated universally unique identifier.
        steamid: string, // 64bit SteamID of the user.
      },
      response:{
        [tracking: string]: TrackedSkin[] // i.e. "list name": "tracked items array"
      },
    },
    {
      method: "POST",
      URL:"/user/:id/tracking",
      body: {
        item: string, // i.e. AK-47
        name: string, // i.e. Aquamarine Revenge
        exterior: string, // i.e. FN | MW | FT | WW | BS
        category: string, // i.e. Normal | Souvenir | StatTrak 
      },
      response:{
        200 OK
      },
    },
  ]
        
      },
      response:{
        
      },
    },
  ]
        
      },
      response:{
        
      },
    },
  ]
```

## Drawbacks

Why should we not do this?

## Alternatives

What other designs have been considered? What is the impact of not doing this?

## Unresolved questions

What parts of the design are still to be done?

image_url
image_url_steam
REQUIRES SUBSCRIPTION [csgoskins.gg API](https://csgoskins.gg/docs/)
GET /api/v1/prices

[Skinport API](https://docs.skinport.com/)
GET /v1/items

[csfloat](https://docs.csfloat.com)
GET https://csfloat.com/api/v1/listings


### API Endpoint

```
POST /user/:id
```