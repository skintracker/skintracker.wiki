# RFC 0001 - User Model

**RFC ID:** 0001

**Feature Name:** User Model

**Type:** Feature, API Spec

**Start Date:** 2023-10-12

**Author:** [@crooney36](https://github.com/crooney36) [@nazhang8888](https://github.com/nazhang8888)

**JIRA issues:** N/A

## Summary

The user model draws from the steam API and internal SQL tables to synthesize its data. The purpose of this model is to facilitate a user-centered design approach, ultimately leading to more successful and user-friendly software and systems.

## Motivation

We require a representation of the user in the form of data that manifests as an object consisting of various properties. These properties help to clarify requirements, prioritize use cases, and ensures usability improvement.  

## Detailed Design

### GetPlayerSummaries (v0002)

**Example URL**: 
`http://api.steampowered.com/ISteamUser/GetPlayerSummaries/v0002/?key=XXXXXXXXXXXXXXXXXXXXXXX&steamids=76561197960435530` 
- This will show Robin Walker's profile information.

**Description**: 
Returns basic profile information for a list of 64-bit Steam IDs.

**Arguments**:
- `steamids`: Comma-delimited list of 64 bit Steam IDs to return profile information for. Up to 100 Steam IDs can be requested.
- `format`: Output format. Options are `json` (default), `xml`, or `vdf`.

**Return Value**: 
Some data associated with a Steam account may be hidden if the user has their profile visibility set to "Friends Only" or "Private". In that case, only public data will be returned.

### Public Data

- `steamid`: 64bit SteamID of the user
- `personaname`: The player's persona name (display name)
- `profileurl`: The full URL of the player's Steam Community profile.
- `avatar`: The full URL of the player's 32x32px avatar. If the user hasn't configured an avatar, this will be the default "?" avatar.
- `avatarmedium`: The full URL of the player's 64x64px avatar. If the user hasn't configured an avatar, this will be the default "?" avatar.

### User Model

```ts
interface User {
    steamid: string // 64bit SteamID of the user.
    personaname: string // The player's persona name (display name).
    profileurl: string // The full URL of the player's Steam Community profile.
    avatar: string // The full URL of the player's 32x32px avatar. If the user hasn't configured an avatar, this will be the default "?" avatar.
    avatarmedium: string // The full URL of the player's 64x64px avatar. If the user hasn't configured an avatar, this will be the default "?" avatar.
    tracking: TrackedSkin[] // skin model already exists not writing lel.
}
```

## Drawbacks

As it currently stands, the user model is not equipped to handle additional functionalities such as user preferences, user activity history, or security-related features. There may be security and privacy concerns, especially when dealing with user profiles in the context of monetization (e.g. subscription service). The interface does not currently allow for additional user-specific data or customization.

## Alternatives

There are no alternatives.

## Unresolved questions



