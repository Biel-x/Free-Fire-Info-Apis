1650614996> [!NOTE]
> This is an English translation of the original Brazilian Portuguese documentation. Some terms may not be perfectly translated.

# Free Fire Info API Documentation

This API provides access to a variety of information about players, guilds, and other data from the game Free Fire.

**Base URL:** `https://api-info.ffapi.cloud`

**Supported Regions:** BR (Brazil), SG (Singapore/SEA), IND (India), BD (Bangladesh), and others.

## Endpoints

### 1. `/api/access-token-gen`

**Method:** `GET`

**Description:** Decrypts an EAT token to obtain an access token.

**Parameters:**

- `eat_token` (string, required): The EAT token to be decrypted.

**Success Response (200 OK):**

```json
{
  "eat_token": "...",
  "access_token": "...",
  "decrypted": true
}
```

**Error Response (200 OK):**

```json
{
  "error": "invalid-eat-token",
  "decrypted": false
}
```

---

### 2. `/api/search_by_nickname`

**Method:** `GET`

**Description:** Searches for players by nickname.

**Parameters:**

- `nickname` (string, required): The nickname to search for.
- `region` (string, required): The region for the search. Can be `all` to search in all regions.

**Success Response (200 OK):**

```json
{
    "count": 1,
    "dev": "@bielzGG",
    "results": [
        {
            "accountId": "...",
            "nickname": "...",
            "region": "..."
        }
    ]
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **200 OK:** `{"success": false, "error": "search_failed", "count": 0, "dev": "@bielzGG"}`

---

### 3. `/api/info_player`

**Method:** `GET`

**Description:** Gets detailed information for a player.

**Parameters:**

- `uid` (string, required): The player's UID.
- `region` (string, required): The player's region.
- `clothes` (boolean, optional): If `true`, returns information about the player's clothes.

**Success Response (200 OK):**

```json
{
    "basicInfo": {
        "nickname": "...",
        "level": ...
    },
    "profileInfo": {
        "clothes": {
            "ids": [...],
            "images": [...]
        }
    }
}
```

**Error Responses:**

- **200 OK:** `{"error": "player_not_found"}`
- **200 OK:** `{"success": false, "error": "invalid_request"}`
- **200 OK:** `{"success": false, "message": "region_not_implemented_or_no_valid_account"}`

---

### 4. `/api/search_guild_id`

**Method:** `GET`

**Description:** Searches for a guild by ID.

**Parameters:**

- `id` (string, required): The guild ID.
- `region` (string, required): The guild's region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "clanInfo": {
        "clanName": "...",
        "clanId": "..."
    }
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_guild_id"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **404 Not Found:** `{"error": "guild_not_found"}`

---

### 5. `/api/change_nick`

**Method:** `GET`

**Description:** Changes a player's nickname.

**Parameters:**

- `nickname` (string, required): The new nickname.
- `access_token` (string, required): The player's access token.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "nickname changed successfully!",
    "old_nickname": "...",
    "new_nickname": "...",
    "account_id": "..."
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid request"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken invalid"}`
- **400 Bad Request:** `{"success": false, "error": "Failed to authenticate"}`
- **400 Bad Request:** `{"success": false, "message": "this nickname is already in use"}`
- **400 Bad Request:** `{"success": false, "error": "Invalid_Name_Length"}`
- **400 Bad Request:** `{"success": false, "message": "the account does not have a nickname change"}`
- **500 Internal Server Error:** `{"success": false, "message": "Failed to change nickname"}`

---

### 6. `/api/wishlist`

**Method:** `GET`

**Description:** Gets a player's wishlist.

**Parameters:**

- `id` (string, required): The player's ID.
- `region` (string, required): The player's region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "wishlistBasicInfo": {
        "Items": [...]
    }
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **404 Not Found:** `{"success": false, "error": "failed_to_get_wishlist"}`
- **404 Not Found:** `{"success": false, "error": "no items found in this player's wishlist"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed_to_parse_response"}`

---

### 7. `/api/bio_change`

**Method:** `GET`

**Description:** Changes a player's bio.

**Parameters:**

- `new_bio` (string, required): The new bio.
- `access_token` (string, required): The player's access token.
- `region` (string, required): The player's region.

**Success Response (200 OK):**

```json
{
    "success": "true",
    "message": "Bio Updated Successfully!",
    "new_bio": "...",
    "old_bio": "...",
    "nickname": "..."
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid request"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken invalid"}`
- **400 Bad Request:** `{"success": false, "error": "Failed to authenticate"}`
- **500 Internal Server Error:** `{"success": false, "error": "Failed to update bio"}`

---

### 8. `/api/login`

**Method:** `GET`

**Description:** Authenticates a player.

**Parameters:**

- `access_token` (string, optional): The access token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.
- `emulator` (boolean, optional): If the login is from an emulator.

**Success Response (200 OK):**

```json
{
    "success": true,
    "jwt": "...",
    "emulator": false,
    "domain": "...",
    "FF_version": "...",
    "FF_client": "...",
    "OB_Auth": "..."
}
```

**Error Responses:**

- **200 OK:** `{"success": false, "status": "INVALID_GUEST", "message": "uid and password are incorrect, please check."}`
- **200 OK:** `{"success": false, "error": "missing access_token or uid/password"}`
- **200 OK:** `{"success": false, "error": "INVALID_TOKEN", "message": "AccessToken invalid."}`
- **200 OK:** `{"success": false, "message": "unregistered or banned account"}`

---

### 9. `/api/guest`

**Method:** `GET`

**Description:** Gets information for a guest account.

**Parameters:**

- `guest_uid` (string, required): The guest account UID.
- `guest_password` (string, required): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "guest account information successfully obtained!",
    "guestBasicInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing guest_uid or guest_password"}`
- **400 Bad Request:** `{"success": false, "error": "guest password or uid is incorrect"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to connect to api"}`

---

### 10. `/api/v1/token`

**Method:** `GET`

**Description:** Inspects an access token.

**Parameters:**

- `access_token` (string, required): The access token.
- `token_type` (string, optional): The token type (`game` or `web`).

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "token information obtained successfully!",
    "tokenBasicInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken Invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to inspect token"}`

---

### 11. `/api/leaderboard`

**Method:** `GET`

**Description:** Gets the leaderboard for a region.

**Parameters:**

- `region` (string, required): The leaderboard region.

**Success Response (200 OK):**

```json
{
    "success": "true",
    "message": "leaderboard information successfully obtained",
    "leaderboardBasicInfo": [...]
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": "false", "error": "missing region parameter"}`
- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "no token available for this region"}`
- **500 Internal Server Error:** `{"success": "error", "error": "failed to get leaderboard"}`

---

### 12. `/api/banner`

**Method:** `GET`

**Description:** Returns a player's banner.

**Parameters:**

- `uid` (string, optional): The player's UID.
- `region` (string, optional): The player's region.
- `id` (string, optional): The banner ID.
- `format` (string, optional): The image format (`png`, `webp`, `orig`).

**Success Response (200 OK):**

- Returns the banner image.

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing uid/region or id"}`
- **404 Not Found:** `{"success": false, "error": "banner_not_found"}`
- **502 Bad Gateway:** `{"success": false, "error": "upstream_error"}`

---

### 13. `/api/leaderboard_pass`

**Method:** `GET`

**Description:** Gets the elite pass leaderboard for a region.

**Parameters:**

- `region` (string, required): The leaderboard region.

**Success Response (200 OK):**

```json
{
    "success": "true",
    "message": "pass leaderboard information successfully obtained",
    "leaderboardPass": [...]
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": "false", "error": "missing region parameter"}`
- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "no token available for this region"}`
- **500 Internal Server Error:** `{"success": "false", "error": "failed to get pass leaderboard"}`

---

### 14. `/api/leaderboard_pass_global`

**Method:** `GET`

**Description:** Gets the global elite pass leaderboard.

**Success Response (200 OK):**

```json
{
    "success": "true",
    "message": "global pass placement successfully achieved!",
    "leaderboardGlobalPass": [...]
}
```

**Error Responses:**

- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "leaderboard_not_found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "failed to get global pass leaderboard"}`

---

### 15. `/api/craftland`

**Method:** `GET`

**Description:** Gets information for a Craftland map.

**Parameters:**

- `map_code` (string, required): The map code.
- `region` (string, required): The region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "workshopInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing map_code or region"}`
- **400 Bad Request:** `{"success": false, "error": "region_not_implemented"}`
- **404 Not Found:** `{"success": false, "error": "invalid_workshop_code"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed_to_parse_workshop_data"}`

---

### 16. `/api/revoke_token`

**Method:** `GET`

**Description:** Revokes an access token.

**Parameters:**

- `access_token` (string, required): The access token to be revoked.

**Success Response (200 OK):**

```json
{
    "status": "success",
    "message": "token revoked successfully!"
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token"}`
- **400 Bad Request:** `{"success": false, "error": "token already revoked or invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "error during token revocation process"}`

---

### 17. `/api/check_banned` / `/api/check_ban`

**Method:** `GET`

**Description:** Checks if a player is banned.

**Parameters:**

- `id` (string, required): The player's UID.
- `region` (string, optional): The player's region.

**Success Response (200 OK):**

```json
{
    "message": "OK",
    "details": {
        "PlayerNickname": "...",
        "PlayerRegion": "...",
        "PlayerLevel": ...,
        "PlayerLiked": ...,
        "is_banned": "yes"|"no",
        "banned_period": ...
    }
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": "false", "error": "missing parameters"}`
- **400 Bad Request:** `{"success": "false", "error": "invalid_id"}`
- **404 Not Found:** `{"success": "false", "error": "player_not_found"}`
- **500 Internal Server Error:** `{"success": "false", "message": "failed to fetch ban data"}`

---

### 18. `/api/version`

**Method:** `GET`

**Description:** Gets information about the API version.

**Success Response (200 OK):**

```json
{
    "status": "success",
    "serverStatus": {...},
    "ffRelease": {...}
}
```

**Error Responses:**

- **502 Bad Gateway:** `{"status": "error", "message": "Invalid response from external version service"}`
- **503 Service Unavailable:** `{"status": "error", "message": "Failed to connect to external version service"}`

---

### 19. `/api/wishlist_remove`

**Method:** `GET`, `POST`

**Description:** Removes an item from the wishlist.

**Parameters:**

- `item_id` (string, required): The ID of the item to be removed.
- `access_token` (string, optional): The access token.
- `jwt` (string, optional): The JWT token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.
- `region` (string, required): The region.

**Success Response (200 OK):**

```json
{
    "status": "success",
    "message": "Items removed from wishlist."
}
```

**Error Responses:**

- **400 Bad Request:** `{"status": "error", "message": "Missing required parameters"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"status": "FAILED_TO_REMOVE", "message": "item_id probably invalid."}`

---

### 20. `/api/wishlist_add`

**Method:** `GET`, `POST`

**Description:** Adds an item to the wishlist.

**Parameters:**

- `item_id` (string, required): The ID of the item to be added.
- `access_token` (string, optional): The access token.
- `jwt` (string, optional): The JWT token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.
- `region` (string, required): The region.

**Success Response (200 OK):**

```json
{
    "status": "success",
    "message": "Items added to wishlist."
}
```

**Error Responses:**

- **400 Bad Request:** `{"status": "error", "message": "Missing required parameters"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"status": "FAILED_TO_ADD", "message": "item_id probably invalid."}`

---

### 21. `/api/nick`

**Method:** `GET`

**Description:** Gets a player's nickname by ID.

**Parameters:**

- `id` (string, required): The player's UID.
- `region` (string, optional): The player's region.

**Success Response (200 OK):**

```json
{
    "player_nickname": "...",
    "player_region": "...",
    "player_liked": ...,
    "player_level": ...
}
```

**Error Responses:**

- **400 Bad Request:** `{"error": "missing id parameter"}`
- **400 Bad Request:** `{"error": "invalid id parameter"}`
- **404 Not Found:** `{"error": "player_not_found"}`

---

### 22. `/api/join_guild`

**Method:** `GET`

**Description:** Sends a request to join a guild.

**Parameters:**

- `clan_id` (string, required): The guild ID.
- `access_token` (string, optional): The access token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "Guild join request sent successfully!"
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing clan_id"}`
- **400 Bad Request:** `{"success": false, "error": "invalid clan_id"}`
- **400 Bad Request:** `{"success": false, "error": "already in a guild"}`
- **404 Not Found:** `{"success": false, "error": "guild not found"}`

---

### 23. `/api/diamonds`

**Method:** `GET`

**Description:** Gets the amount of diamonds in an account.

**Parameters:**

- `access_token` (string, optional): The access token.
- `jwt` (string, optional): The JWT token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.
- `region` (string, required): The region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "Diamond information successfully obtained!",
    "accountDiamondsBasicInfo": {
        "nickname": "...",
        "diamonds": ...,
        "gold": ...,
        "last_recharge": ...,
        "total_diamonds": ...
    }
}
```

**Error Responses:**

- **400 Bad Request:** `{"status": "error", "message": "Missing region or authentication credentials"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"error": "failed_to_fetch_account_details"}`

---

### 24. `/api/like_response`

**Method:** `GET`

**Description:** Gets a player's like information.

**Parameters:**

- `id` (string, required): The player's UID.
- `region` (string, required): The player's region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "Successfully obtained player information!",
    "playerLikeInfo": {
        "nickname": "...",
        "region": "...",
        "liked": ...,
        "level": ...,
        "exp": ...
    }
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **200 OK:** `{"error": "player_not_found"}`

---

### 25. `/api/add_friend`

**Method:** `GET`

**Description:** Adds a friend.

**Parameters:**

- `id` (string, required): The ID of the friend to be added.
- `access_token` (string, optional): The access token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "Friend request sent successfully!"
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_or_missing_id"}`
- **400 Bad Request:** `{"success": false, "error": "already_friends"}`
- **401 Unauthorized:** `{"success": false, "error": "authentication_failed", "details": "..."}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 26. `/api/remove_friend`

**Method:** `GET`

**Description:** Removes a friend.

**Parameters:**

- `id` (string, required): The ID of the friend to be removed.
- `access_token` (string, optional): The access token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "Friend removed successfully!"
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_or_missing_id"}`
- **400 Bad Request:** `{"success": false, "error": "not_friends"}`
- **401 Unauthorized:** `{"success": false, "error": "authentication_failed", "details": "..."}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 27. `/api/get_friends`

**Method:** `GET`

**Description:** Gets the friends list.

**Parameters:**

- `access_token` (string, optional): The access token.
- `uid` (string, optional): The guest account UID.
- `password` (string, optional): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "friends successfully obtained!",
    "FriendsBasicInfo": [...]
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token or uid/password"}`
- **401 Unauthorized:** `{"success": false, "error": "AccessToken invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to get friends"}`

---

### 28. `/api/basic_info`

**Method:** `GET`

**Description:** Gets basic information for a player.

**Parameters:**

- `id` (string, required): The player's UID.
- `region` (string, required): The player's region.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "basic information successfully obtained!",
    "basicInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing id or region parameter"}`
- **400 Bad Request:** `{"success": false, "error": "invalid id parameter"}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 29. `/api/info_player_cached`

**Method:** `GET`

**Description:** Gets detailed information for a player (with cache).

**Parameters:**

- `uid` (string, required): The player's UID.
- `region` (string, required): The player's region.
- `clothes` (boolean, optional): If `true`, returns information about the player's clothes.
- `refresh` (boolean, optional): If `true`, forces a cache refresh.

**Success Response (200 OK):**

- Returns the player's information, with an `X-Cache` header indicating `HIT` or `MISS`.

**Error Responses:**

- **200 OK:** `{"error": "player_not_found"}`

---

### 30. `/api/guest/check_airdrop`

**Method:** `GET`

**Description:** Checks a guest account's airdrop.

**Parameters:**

- `uid` (string, optional): The guest account UID.
- `pass` (string, optional): The guest account password.
- `access_token` (string, optional): The access token.

**Success Response (200 OK):**

```json
{
    "status": "success",
    "AirDropInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"status": "error", "message": "missing credentials"}`
- **401 Unauthorized:** `{"status": "error", "message": "authentication failed"}`
- **500 Internal Server Error:** `{"status": "error", "message": "failed to fetch airdrop info"}`

---

### 31. `/api/check_guest_ban`

**Method:** `GET`

**Description:** Checks the ban status of a guest account.

**Parameters:**

- `uid` (string, required): The guest account UID.
- `password` (string, required): The guest account password.

**Success Response (200 OK):**

```json
{
    "success": true,
    "message": "guest account information successfully obtained!",
    "guestAccountInfo": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "missing uid or password"}`
- **400 Bad Request:** `{"success": false, "error": "guest password or uid is incorrect"}`
- **404 Not Found:** `{"success": false, "error": "account_not_found"}`

---

### 32. `/api/checar_ban`

**Method:** `GET`

**Description:** Checks the ban status of an account.

**Parameters:**

- `uid` (string, optional): The account UID.
- `pass` (string, optional): The account password.
- `access_token` (string, optional): The access token.

**Success Response (200 OK):**

```json
{
    "status": "ok",
    "msg": "account_not_banned",
    ...
}
```

**Error Responses:**

- **400 Bad Request:** `{"status": "error", "message": "missing credentials"}`
- **400 Bad Request:** `{"status": "error", "message": "invalid uid or password"}`
- **500 Internal Server Error:** `{"status": "error", "message": "failed to get account info"}`

---

### 33. `/api/gerar_token`

**Method:** `GET`

**Description:** Generates an access token from a webtoken.

**Parameters:**

- `webtoken` (string, required): The webtoken.

**Success Response (200 OK):**

```json
{
    "accountNickname": "...",
    "accountID": ...,
    "accountLevel": ...,
    "accountSignature": "...",
    "accountToken": "...",
    "accountHost": "...",
    "accountPlatform": "..."
}
```

**Error Responses:**

- **400 Bad Request:** `{"error": "INVALID_WEB_TOKEN"}`
- **500 Internal Server Error:** `{"error": "INVALID_WEB_TOKEN"}`

---

### 34. `/api/stats`

**Method:** `GET`

**Description:** Gets a player's statistics.

**Parameters:**

- `id` (string, required): The player's UID.
- `region` (string, required): The player's region.
- `mode` (string, required): The game mode (`cs` or `br`).

**Success Response (200 OK):**

- For `mode=cs`:
```json
{
    "uid": "...",
    "results": {
        "cs_career": {...},
        "clash_squad": {...},
        "cs_ranked": {...}
    }
}
```
- For `mode=br`:
```json
{
    "BR_CAREER": {
        "solo_stats": {...},
        "duo_stats": {...},
        "squad_stats": {...}
    },
    "BR_CLASSIC": {...},
    "BR_RANKED": {...}
}
```

**Error Responses:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_mode"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`

---

### 35. `/api/v1/ff/<string:image_type>/<string:image_format>`

**Method:** `GET`

**Description:** Serves game images (avatars, clothes).

**Parameters:**

- `image_type` (string, required): `avatar` or `clothes`.
- `image_format` (string, required): `png`, `webp`, or `jpeg`.
- `image` (string, required): The image hash.

**Success Response (200 OK):**

- Returns the requested image.

**Error Responses:**

- **400 Bad Request:** `{"error": "Invalid request"}`
- **404 Not Found:** `{"error": "File not found"}`

---

### 36. `/api/info_player_cached`

**Method:** `GET`

**Description:** Gets detailed information for a player (with cache).

**Parameters:**

- `uid` (string, required): The player's UID.
- `region` (string, required): The player's region.
- `clothes` (boolean, optional): If `true`, returns information about the player's clothes.
- `refresh` (boolean, optional): If `true`, forces a cache refresh.

**Success Response (200 OK):**

- Returns the player's information, with an `X-Cache` header indicating `HIT` or `MISS`.

**Error Responses:**

- **200 OK:** `{"error": "player_not_found"}`

---
