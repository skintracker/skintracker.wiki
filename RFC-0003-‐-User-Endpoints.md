# RFC Template

**RFC ID:** 0003

**Feature Name:** User Endpoints

**Type:** Feature, API Spec

**Start Date:** 2023-10-13

**Author:** [@nazhang8888](https://github.com/nazhang8888)

**Related components:** @skintracker/api

## Summary

One paragraph explanation of the feature.

## Motivation

Why are we doing this? What use cases does it support? What is the expected outcome?

## Detailed design

This is the bulk of the RFC. Explain the design in enough detail for somebody familiar with the network to understand, and for somebody familiar with the code practices to implement. This should get into specifics and corner-cases, and include examples of how the feature is used.

```ts
const USER_ENDPOINTS = [
    {
      method: "GET",
      URL:"/user/:id/tracking",
      body: {
      uuid: string, // 128bit values cryptographically generated univerally unique identifier.
      steamid: string, // 64bit SteamID of the user.
      
      },
      response:{
        [tracking: string]: TrackedSkin[] // i.e. "list name": "watched items"
      },
    },
    {
      method: "POST",
      URL:"/user/",
      body: {
        
        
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


### API Endpoint

```
POST /user/:id
```