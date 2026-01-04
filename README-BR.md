# Documentação da API Free Fire Info

Esta API permite o acesso a uma variedade de informações sobre jogadores, guildas e outros dados do jogo Free Fire. 

**URL Base:** `https://api-info.ffapi.cloud`

**Regiões Suportadas:** BR (Brasil), SG (Singapura/SEA), IND (Índia), BD (Bangladesh) e outras.

## Endpoints

### 1. `/api/access-token-gen`

**Método:** `GET`

**Descrição:** Descriptografa um token EAT para obter um token de acesso.

**Parâmetros:**

- `eat_token` (string, obrigatório): O token EAT a ser descriptografado.

**Resposta de Sucesso (200 OK):**

```json
{
  "eat_token": "...",
  "access_token": "...",
  "decrypted": true
}
```

**Resposta de Erro (200 OK):**

```json
{
  "error": "invalid-eat-token",
  "decrypted": false
}
```

---

### 2. `/api/search_by_nickname`

**Método:** `GET`

**Descrição:** Procura jogadores por nickname.

**Parâmetros:**

- `nickname` (string, obrigatório): O nickname a ser procurado.
- `region` (string, obrigatório): A região para a busca. Pode ser `all` para buscar em todas as regiões.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **200 OK:** `{"success": false, "error": "search_failed", "count": 0, "dev": "@bielzGG"}`

---

### 3. `/api/info_player`

**Método:** `GET`

**Descrição:** Obtém informações detalhadas de um jogador.

**Parâmetros:**

- `uid` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.
- `clothes` (boolean, opcional): Se `true`, retorna informações sobre as roupas do jogador.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **200 OK:** `{"error": "player_not_found"}`
- **200 OK:** `{"success": false, "error": "invalid_request"}`
- **200 OK:** `{"success": false, "message": "region_not_implemented_or_no_valid_account"}`

---

### 4. `/api/search_guild_id`

**Método:** `GET`

**Descrição:** Procura uma guilda pelo ID.

**Parâmetros:**

- `id` (string, obrigatório): O ID da guilda.
- `region` (string, obrigatório): A região da guilda.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "clanInfo": {
        "clanName": "...",
        "clanId": "..."
    }
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_guild_id"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **404 Not Found:** `{"error": "guild_not_found"}`

---

### 5. `/api/change_nick`

**Método:** `GET`

**Descrição:** Altera o nickname de um jogador.

**Parâmetros:**

- `nickname` (string, obrigatório): O novo nickname.
- `access_token` (string, obrigatório): O token de acesso do jogador.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "nickname changed successfully!",
    "old_nickname": "...",
    "new_nickname": "...",
    "account_id": "..."
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid request"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken invalid"}`
- **400 Bad Request:** `{"success": false, "error": "Failed to authenticate"}`
- **400 Bad Request:** `{"success": false, "message": "this nickname is already in use"}`
- **400 Bad Request:** `{"success": false, "error": "Invalid_Name_Length"}`
- **400 Bad Request:** `{"success": false, "message": "the account does not have a nickname change"}`
- **500 Internal Server Error:** `{"success": false, "message": "Failed to change nickname"}`

---

### 6. `/api/wishlist`

**Método:** `GET`

**Descrição:** Obtém a lista de desejos de um jogador.

**Parâmetros:**

- `id` (string, obrigatório): O ID do jogador.
- `region` (string, obrigatório): A região do jogador.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "wishlistBasicInfo": {
        "Items": [...]
    }
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **404 Not Found:** `{"success": false, "error": "failed_to_get_wishlist"}`
- **404 Not Found:** `{"success": false, "error": "no items found in this player's wishlist"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed_to_parse_response"}`

---

### 7. `/api/bio_change`

**Método:** `GET`

**Descrição:** Altera a biografia de um jogador.

**Parâmetros:**

- `new_bio` (string, obrigatório): A nova biografia.
- `access_token` (string, obrigatório): O token de acesso do jogador.
- `region` (string, obrigatório): A região do jogador.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": "true",
    "message": "Bio Updated Successfully!",
    "new_bio": "...",
    "old_bio": "...",
    "nickname": "..."
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid request"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken invalid"}`
- **400 Bad Request:** `{"success": false, "error": "Failed to authenticate"}`
- **500 Internal Server Error:** `{"success": false, "error": "Failed to update bio"}`

---

### 8. `/api/login`

**Método:** `GET`

**Descrição:** Autentica um jogador.

**Parâmetros:**

- `access_token` (string, opcional): O token de acesso.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.
- `emulator` (boolean, opcional): Se o login é de um emulador.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **200 OK:** `{"success": false, "status": "INVALID_GUEST", "message": "uid and password are incorrect, please check."}`
- **200 OK:** `{"success": false, "error": "missing access_token or uid/password"}`
- **200 OK:** `{"success": false, "error": "INVALID_TOKEN", "message": "AccessToken invalid."}`
- **200 OK:** `{"success": false, "message": "unregistered or banned account"}`

---

### 9. `/api/guest`

**Método:** `GET`

**Descrição:** Obtém informações de uma conta guest.

**Parâmetros:**

- `guest_uid` (string, obrigatório): O UID da conta guest.
- `guest_password` (string, obrigatório): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "guest account information successfully obtained!",
    "guestBasicInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing guest_uid or guest_password"}`
- **400 Bad Request:** `{"success": false, "error": "guest password or uid is incorrect"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to connect to api"}`

---

### 10. `/api/v1/token`

**Método:** `GET`

**Descrição:** Inspeciona um token de acesso.

**Parâmetros:**

- `access_token` (string, obrigatório): O token de acesso.
- `token_type` (string, opcional): O tipo de token (`game` ou `web`).

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "token information obtained successfully!",
    "tokenBasicInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token"}`
- **400 Bad Request:** `{"success": false, "error": "AccessToken Invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to inspect token"}`

---

### 11. `/api/leaderboard`

**Método:** `GET`

**Descrição:** Obtém o leaderboard de uma região.

**Parâmetros:**

- `region` (string, obrigatório): A região do leaderboard.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": "true",
    "message": "leaderboard information successfully obtained",
    "leaderboardBasicInfo": [...]
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": "false", "error": "missing region parameter"}`
- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "no token available for this region"}`
- **500 Internal Server Error:** `{"success": "error", "error": "failed to get leaderboard"}`

---

### 12. `/api/banner`

**Método:** `GET`

**Descrição:** Retorna o banner de um jogador.

**Parâmetros:**

- `uid` (string, opcional): O UID do jogador.
- `region` (string, opcional): A região do jogador.
- `id` (string, opcional): O ID do banner.
- `format` (string, opcional): O formato da imagem (`png`, `webp`, `orig`).

**Resposta de Sucesso (200 OK):**

- Retorna a imagem do banner.

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing uid/region or id"}`
- **404 Not Found:** `{"success": false, "error": "banner_not_found"}`
- **502 Bad Gateway:** `{"success": false, "error": "upstream_error"}`

---

### 13. `/api/leaderboard_pass`

**Método:** `GET`

**Descrição:** Obtém o leaderboard do passe de elite de uma região.

**Parâmetros:**

- `region` (string, obrigatório): A região do leaderboard.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": "true",
    "message": "pass leaderboard information successfully obtained",
    "leaderboardPass": [...]
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": "false", "error": "missing region parameter"}`
- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "no token available for this region"}`
- **500 Internal Server Error:** `{"success": "false", "error": "failed to get pass leaderboard"}`

---

### 14. `/api/leaderboard_pass_global`

**Método:** `GET`

**Descrição:** Obtém o leaderboard global do passe de elite.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": "true",
    "message": "global pass placement successfully achieved!",
    "leaderboardGlobalPass": [...]
}
```

**Respostas de Erro:**

- **404 Not Found:** `{"success": "false", "error": "no players found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "leaderboard_not_found"}`
- **500 Internal Server Error:** `{"success": "false", "error": "failed to get global pass leaderboard"}`

---

### 15. `/api/craftland`

**Método:** `GET`

**Descrição:** Obtém informações de um mapa do modo Craftland.

**Parâmetros:**

- `map_code` (string, obrigatório): O código do mapa.
- `region` (string, obrigatório): A região.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "workshopInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing map_code or region"}`
- **400 Bad Request:** `{"success": false, "error": "region_not_implemented"}`
- **404 Not Found:** `{"success": false, "error": "invalid_workshop_code"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed_to_parse_workshop_data"}`

---

### 16. `/api/revoke_token`

**Método:** `GET`

**Descrição:** Revoga um token de acesso.

**Parâmetros:**

- `access_token` (string, obrigatório): O token de acesso a ser revogado.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "success",
    "message": "token revoked successfully!"
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token"}`
- **400 Bad Request:** `{"success": false, "error": "token already revoked or invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "error during token revocation process"}`

---

### 17. `/api/check_banned` / `/api/check_ban`

**Método:** `GET`

**Descrição:** Verifica se um jogador está banido.

**Parâmetros:**

- `id` (string, obrigatório): O UID do jogador.
- `region` (string, opcional): A região do jogador.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **400 Bad Request:** `{"success": "false", "error": "missing parameters"}`
- **400 Bad Request:** `{"success": "false", "error": "invalid_id"}`
- **404 Not Found:** `{"success": "false", "error": "player_not_found"}`
- **500 Internal Server Error:** `{"success": "false", "message": "failed to fetch ban data"}`

---

### 18. `/api/version`

**Método:** `GET`

**Descrição:** Obtém informações sobre a versão da API.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "success",
    "serverStatus": {...},
    "ffRelease": {...}
}
```

**Respostas de Erro:**

- **502 Bad Gateway:** `{"status": "error", "message": "Invalid response from external version service"}`
- **503 Service Unavailable:** `{"status": "error", "message": "Failed to connect to external version service"}`

---

### 19. `/api/wishlist_remove`

**Método:** `GET`, `POST`

**Descrição:** Remove um item da lista de desejos.

**Parâmetros:**

- `item_id` (string, obrigatório): O ID do item a ser removido.
- `access_token` (string, opcional): O token de acesso.
- `jwt` (string, opcional): O token JWT.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.
- `region` (string, obrigatório): A região.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "success",
    "message": "Items removed from wishlist."
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"status": "error", "message": "Missing required parameters"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"status": "FAILED_TO_REMOVE", "message": "item_id probably invalid."}`

---

### 20. `/api/wishlist_add`

**Método:** `GET`, `POST`

**Descrição:** Adiciona um item à lista de desejos.

**Parâmetros:**

- `item_id` (string, obrigatório): O ID do item a ser adicionado.
- `access_token` (string, opcional): O token de acesso.
- `jwt` (string, opcional): O token JWT.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.
- `region` (string, obrigatório): A região.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "success",
    "message": "Items added to wishlist."
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"status": "error", "message": "Missing required parameters"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"status": "FAILED_TO_ADD", "message": "item_id probably invalid."}`

---

### 21. `/api/nick`

**Método:** `GET`

**Descrição:** Obtém o nickname de um jogador pelo ID.

**Parâmetros:**

- `id` (string, obrigatório): O UID do jogador.
- `region` (string, opcional): A região do jogador.

**Resposta de Sucesso (200 OK):**

```json
{
    "player_nickname": "...",
    "player_region": "...",
    "player_liked": ...,
    "player_level": ...
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"error": "missing id parameter"}`
- **400 Bad Request:** `{"error": "invalid id parameter"}`
- **404 Not Found:** `{"error": "player_not_found"}`

---

### 22. `/api/join_guild`

**Método:** `GET`

**Descrição:** Envia um pedido para entrar em uma guilda.

**Parâmetros:**

- `clan_id` (string, obrigatório): O ID da guilda.
- `access_token` (string, opcional): O token de acesso.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "Guild join request sent successfully!"
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing clan_id"}`
- **400 Bad Request:** `{"success": false, "error": "invalid clan_id"}`
- **400 Bad Request:** `{"success": false, "error": "already in a guild"}`
- **404 Not Found:** `{"success": false, "error": "guild not found"}`

---

### 23. `/api/diamonds`

**Método:** `GET`

**Descrição:** Obtém a quantidade de diamantes de uma conta.

**Parâmetros:**

- `access_token` (string, opcional): O token de acesso.
- `jwt` (string, opcional): O token JWT.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.
- `region` (string, obrigatório): A região.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **400 Bad Request:** `{"status": "error", "message": "Missing region or authentication credentials"}`
- **401 Unauthorized:** `{"status": "INVALID_TOKEN", "message": "AccessToken Invalid."}`
- **500 Internal Server Error:** `{"error": "failed_to_fetch_account_details"}`

---

### 24. `/api/like_response`

**Método:** `GET`

**Descrição:** Obtém informações de likes de um jogador.

**Parâmetros:**

- `id` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **200 OK:** `{"error": "player_not_found"}`

---

### 25. `/api/add_friend`

**Método:** `GET`

**Descrição:** Adiciona um amigo.

**Parâmetros:**

- `id` (string, obrigatório): O ID do amigo a ser adicionado.
- `access_token` (string, opcional): O token de acesso.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "Friend request sent successfully!"
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_or_missing_id"}`
- **400 Bad Request:** `{"success": false, "error": "already_friends"}`
- **401 Unauthorized:** `{"success": false, "error": "authentication_failed", "details": "..."}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 26. `/api/remove_friend`

**Método:** `GET`

**Descrição:** Remove um amigo.

**Parâmetros:**

- `id` (string, obrigatório): O ID do amigo a ser removido.
- `access_token` (string, opcional): O token de acesso.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "Friend removed successfully!"
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_or_missing_id"}`
- **400 Bad Request:** `{"success": false, "error": "not_friends"}`
- **401 Unauthorized:** `{"success": false, "error": "authentication_failed", "details": "..."}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 27. `/api/get_friends`

**Método:** `GET`

**Descrição:** Obtém a lista de amigos.

**Parâmetros:**

- `access_token` (string, opcional): O token de acesso.
- `uid` (string, opcional): O UID da conta guest.
- `password` (string, opcional): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "friends successfully obtained!",
    "FriendsBasicInfo": [...]
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing access_token or uid/password"}`
- **401 Unauthorized:** `{"success": false, "error": "AccessToken invalid"}`
- **500 Internal Server Error:** `{"success": false, "error": "failed to get friends"}`

---

### 28. `/api/basic_info`

**Método:** `GET`

**Descrição:** Obtém informações básicas de um jogador.

**Parâmetros:**

- `id` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "basic information successfully obtained!",
    "basicInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing id or region parameter"}`
- **400 Bad Request:** `{"success": false, "error": "invalid id parameter"}`
- **404 Not Found:** `{"success": false, "error": "player_not_found"}`

---

### 29. `/api/info_player_cached`

**Método:** `GET`

**Descrição:** Obtém informações detalhadas de um jogador (com cache).

**Parâmetros:**

- `uid` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.
- `clothes` (boolean, opcional): Se `true`, retorna informações sobre as roupas do jogador.
- `refresh` (boolean, opcional): Se `true`, força a atualização do cache.

**Resposta de Sucesso (200 OK):**

- Retorna as informações do jogador, com um header `X-Cache` indicando `HIT` ou `MISS`.

**Respostas de Erro:**

- **200 OK:** `{"error": "player_not_found"}`

---

### 30. `/api/guest/check_airdrop`

**Método:** `GET`

**Descrição:** Verifica o airdrop de uma conta guest.

**Parâmetros:**

- `uid` (string, opcional): O UID da conta guest.
- `pass` (string, opcional): A senha da conta guest.
- `access_token` (string, opcional): O token de acesso.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "success",
    "AirDropInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"status": "error", "message": "missing credentials"}`
- **401 Unauthorized:** `{"status": "error", "message": "authentication failed"}`
- **500 Internal Server Error:** `{"status": "error", "message": "failed to fetch airdrop info"}`

---

### 31. `/api/check_guest_ban`

**Método:** `GET`

**Descrição:** Verifica o status de banimento de uma conta guest.

**Parâmetros:**

- `uid` (string, obrigatório): O UID da conta guest.
- `password` (string, obrigatório): A senha da conta guest.

**Resposta de Sucesso (200 OK):**

```json
{
    "success": true,
    "message": "guest account information successfully obtained!",
    "guestAccountInfo": {...}
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "missing uid or password"}`
- **400 Bad Request:** `{"success": false, "error": "guest password or uid is incorrect"}`
- **404 Not Found:** `{"success": false, "error": "account_not_found"}`

---

### 32. `/api/checar_ban`

**Método:** `GET`

**Descrição:** Verifica o status de banimento de uma conta.

**Parâmetros:**

- `uid` (string, opcional): O UID da conta.
- `pass` (string, opcional): A senha da conta.
- `access_token` (string, opcional): O token de acesso.

**Resposta de Sucesso (200 OK):**

```json
{
    "status": "ok",
    "msg": "account_not_banned",
    ...
}
```

**Respostas de Erro:**

- **400 Bad Request:** `{"status": "error", "message": "missing credentials"}`
- **400 Bad Request:** `{"status": "error", "message": "invalid uid or password"}`
- **500 Internal Server Error:** `{"status": "error", "message": "failed to get account info"}`

---

### 33. `/api/gerar_token`

**Método:** `GET`

**Descrição:** Gera um token de acesso a partir de um webtoken.

**Parâmetros:**

- `webtoken` (string, obrigatório): O webtoken.

**Resposta de Sucesso (200 OK):**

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

**Respostas de Erro:**

- **400 Bad Request:** `{"error": "INVALID_WEB_TOKEN"}`
- **500 Internal Server Error:** `{"error": "INVALID_WEB_TOKEN"}`

---

### 34. `/api/stats`

**Método:** `GET`

**Descrição:** Obtém as estatísticas de um jogador.

**Parâmetros:**

- `id` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.
- `mode` (string, obrigatório): O modo de jogo (`cs` ou `br`).

**Resposta de Sucesso (200 OK):**

- Para `mode=cs`:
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
- Para `mode=br`:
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

**Respostas de Erro:**

- **400 Bad Request:** `{"success": false, "error": "invalid_request"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_id"}`
- **400 Bad Request:** `{"success": false, "error": "invalid_mode"}`
- **400 Bad Request:** `{"success": false, "message": "region_not_implemented"}`

---

### 35. `/api/v1/ff/<string:image_type>/<string:image_format>`

**Método:** `GET`

**Descrição:** Serve imagens do jogo (avatares, roupas).

**Parâmetros:**

- `image_type` (string, obrigatório): `avatar` ou `clothes`.
- `image_format` (string, obrigatório): `png`, `webp`, ou `jpeg`.
- `image` (string, obrigatório): O hash da imagem.

**Resposta de Sucesso (200 OK):**

- Retorna a imagem solicitada.

**Respostas de Erro:**

- **400 Bad Request:** `{"error": "Invalid request"}`
- **404 Not Found:** `{"error": "File not found"}`

---

### 36. `/api/info_player_cached`

**Método:** `GET`

**Descrição:** Obtém informações detalhadas de um jogador (com cache).

**Parâmetros:**

- `uid` (string, obrigatório): O UID do jogador.
- `region` (string, obrigatório): A região do jogador.
- `clothes` (boolean, opcional): Se `true`, retorna informações sobre as roupas do jogador.
- `refresh` (boolean, opcional): Se `true`, força a atualização do cache.

**Resposta de Sucesso (200 OK):**

- Retorna as informações do jogador, com um header `X-Cache` indicando `HIT` ou `MISS`.

**Respostas de Erro:**

- **200 OK:** `{"error": "player_not_found"}`

---
