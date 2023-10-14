# RFC 0001 - User Model

**Type:** Feature

**Start Date:** 2023-10-12

**Author:** [@crooney36](https://github.com/crooney36) [@nazhang8888](https://github.com/nazhang8888)

**JIRA issues:** N/A

## Summary

One paragraph explanation of the feature.

## Motivation

Why are we doing this? What use cases does it support? What is the expected outcome?

## Detailed design

`

`

## Drawbacks

Why should we not do this?

## Alternatives

What other designs have been considered? What is the impact of not doing this?

## Unresolved questions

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

#### Public Data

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

