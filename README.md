# Telegram Bot API Structured Schema

A machine-readable JSON representation of the Telegram Bot API (objects, methods, members, types, deprecations, version constraints, links, and symbol cross-reference).

## Endpoints

Base URL:
```
https://adastheprime.github.io/botapi-schema
```

- **Version Manifest**: `/versions.json`
- **Latest Release**:
  - `/latest/schema.min.json`: ultra-compact format with 1–2 character keys and no whitespace (recommended for production).
  - `/latest/schema.human.json`: pretty-printed format with full descriptive keys.
- **Pinned Version** (e.g., `v10.5`):
  - `/v{version}/schema.min.json`
  - `/v{version}/schema.human.json`

### Example: `versions.json`

```json
{
  "latest": "v10.5",
  "versions": [
    {
      "version": "10.5",
      "tag": "v10.5",
      "files": {
        "min": "v10.5/schema.min.json",
        "human": "v10.5/schema.human.json"
      }
    }
  ]
}
```

## 1. Top-Level Schema

```json
{
  "version": "1.0.0",
  "bot_api_version": "10.5",
  "generated_at": "2026-12-28T14:30:00Z",
  "stats": {
    "entries": 654,
    "members": 3298,
    "deprecated_entries": 1,
    "deprecated_members": 30
  },
  "sections": [
    {
      "id": "botapi",
      "name": "BotAPI",
      "entries": ["botapi.AcceptedGiftTypes", "botapi.Poll", "botapi.sendMessage"]
    },
    {
      "id": "payments",
      "name": "Payments",
      "entries": ["payments.AffiliateInfo"]
    },
    {
      "id": "passport",
      "name": "Passport",
      "entries": ["passport.EncryptedCredentials"]
    },
    {
      "id": "miniapp",
      "name": "MiniApp",
      "entries": ["miniapp.Accelerometer"]
    }
  ],
  "entries": {
    "botapi.Poll": { "...": "..." }
  }
}
```

### Root Keys

- `version` (`v`): Schema format version.
- `bot_api_version` (`bv`): Telegram Bot API version.
- `generated_at` (`g`): UTC timestamp in ISO-8601 format.
- `stats` (`st`):
  - `entries` (`e`): Total number of objects and methods.
  - `members` (`mb`): Total number of members (fields/parameters) across all entries.
  - `deprecated_entries` (`de`): Count of deprecated entries.
  - `deprecated_members` (`dm`): Count of deprecated members.
- `sections` (`sc`): Ordered list of API sections:
  - `id` (`i`): Section ID (`"botapi"`, `"payments"`, `"passport"`, `"miniapp"`).
  - `name` (`n`): Display name (`"BotAPI"`, `"Payments"`, `"Passport"`, `"MiniApp"`).
  - `entries` (`e`): Ordered list of entry IDs in that section.
- `entries` (`e`): Dictionary keyed by canonical entry `id` for $O(1)$ lookup.

## 2. Entry Object (`entries[id]`)

Optional fields are **omitted** when empty or not applicable.

### All Entry Keys

- `id` (`i`): Canonical ID.
- `section` (`s`): Section ID.
- `name` (`n`): API symbol name.
- `kind` (`k`): `"object"` (`"o"`) or `"method"` (`"m"`).
- `description` (`d`): Clean plain-text description with all HTML stripped.
- `returns` (`r`): *(Methods only, when stated)* Return `TypeNode`.
- `subtypes` (`sb`): *(Polymorphic base objects)* List of implementing entry IDs.
- `deprecation` (`x`): *(When deprecated)* `{ since, replacement? }` (`{ s, r? }`).
  - `since` (`s`): Bot API version where deprecation was introduced (e.g. `"10.4"`).
  - `replacement` (`r`): *(Optional)* Suggested replacement `{ name, id? }` (`{ n, i? }`).
- `links` (`l`): Extracted hyperlinks `[{ text, url, id? }]` (`[{ t, u, i? }]`), where `id` is present when the link targets an entry in this schema.
- `mentions` (`m`): API symbols referenced in `description` `[{ name, id, kind }]` (`[{ n, i, k }]`).
- `formatting` (`f`): *(Omitted when plain text only)* Styled `[start, end]` **UTF-16 code-unit** offset spans into `description`:
  - `type` (`t`): `"code"` (`"c"`), `"bold"` (`"b"`), `"italic"` (`"i"`), or `"link"` (`"a"`).
  - `range` (`r`): `[start, end]` UTF-16 code-unit offsets.
  - `url` (`u`): *(Only when `type == "link"`)* Target URL.
  - `id` (`i`): *(Only when `type == "link"` and target is internal)* Target entry ID.
- `members` (`mb`): List of member objects (object fields, method parameters, or MiniApp functions).

### Method Entry (`botapi.sendMessage`)

```json
{
  "id": "botapi.sendMessage",
  "section": "botapi",
  "name": "sendMessage",
  "kind": "method",
  "description": "Use this method to send text messages. On success, the sent Message is returned.",
  "returns": {
    "kind": "reference",
    "id": "botapi.Message"
  },
  "mentions": [
    {
      "name": "Message",
      "id": "botapi.Message",
      "kind": "object"
    }
  ],
  "members": [
    {
      "id": "botapi.sendMessage.chat_id",
      "name": "chat_id",
      "description": "Unique identifier for the target chat or username of the target channel (in the format @channelusername).",
      "type": {
        "kind": "union",
        "variants": [
          { "kind": "primitive", "value": "integer" },
          { "kind": "primitive", "value": "string" }
        ]
      },
      "required": true,
      "formatting": [
        { "type": "code", "range": [85, 101] }
      ]
    }
    ...
  ]
}
```

### Polymorphic Base Object with `subtypes` (`botapi.BackgroundFill`)

```json
{
  "id": "botapi.BackgroundFill",
  "section": "botapi",
  "name": "BackgroundFill",
  "kind": "object",
  "description": "This object describes the way a background is filled based on the selected colors. Currently, it can be one of:\n• BackgroundFillSolid\n• BackgroundFillGradient\n• BackgroundFillFreeformGradient",
  "subtypes": [
    "botapi.BackgroundFillSolid",
    "botapi.BackgroundFillGradient",
    "botapi.BackgroundFillFreeformGradient"
  ],
  "mentions": [
    { "name": "BackgroundFillSolid", "id": "botapi.BackgroundFillSolid", "kind": "object" },
    { "name": "BackgroundFillGradient", "id": "botapi.BackgroundFillGradient", "kind": "object" },
    { "name": "BackgroundFillFreeformGradient", "id": "botapi.BackgroundFillFreeformGradient", "kind": "object" }
  ]
}
```

### Entry with `links` & `formatting` (`passport.EncryptedCredentials`)

```json
{
  "id": "passport.EncryptedCredentials",
  "section": "passport",
  "name": "EncryptedCredentials",
  "kind": "object",
  "description": "Describes data required for decrypting and authenticating EncryptedPassportElement. See the Telegram Passport Documentation for a complete description of the data decryption and authentication processes.",
  "links": [
    {
      "text": "Telegram Passport Documentation",
      "url": "https://core.telegram.org/passport#receiving-information"
    }
  ],
  "mentions": [
    {
      "name": "EncryptedPassportElement",
      "id": "passport.EncryptedPassportElement",
      "kind": "object"
    }
  ],
  "formatting": [
    {
      "type": "link",
      "range": [90, 121],
      "url": "https://core.telegram.org/passport#receiving-information"
    }
  ]
}
```

## 3. Member Object (`members[]`)

Every member (object field, method parameter, or MiniApp function) has its own resolvable `id` (`{entry_id}.{member_name}`).

### All Member Keys

- `id` (`i`): Canonical member ID (e.g. `"botapi.Poll.correct_option_id"`).
- `name` (`n`): Member name.
- `description` (`d`): Clean plain-text description.
- `type` (`t`): Structured `TypeNode`.
- `required` (`q`): Boolean (`true` or `false`; omitted when N/A or version-only).
- `bot_api_version` (`bv`): *(When version-gated)* Version constraint object supporting:
  - `min` (`m`): Minimum version (e.g. `"8.0"`).
  - `max` (`x`): Maximum version (e.g. `"9.5"`).
  - `eq` (`e`): Exact version (e.g. `"8.0"`).
- `deprecation` (`x`): *(When deprecated)* Same `{ since, replacement? }` (`{ s, r? }`) structure as entries.
- `links` (`l`), `mentions` (`m`), `formatting` (`f`): Same structure as entries (omitted when empty/plain).

## Deprecated Member (`botapi.Poll.correct_option_id`)

```json
{
  "id": "botapi.Poll.correct_option_id",
  "name": "correct_option_id",
  "description": "0-based identifier of the correct answer option. Available only for polls in the quiz mode, which are closed, or was sent (not forwarded) by the bot or to the private chat with the bot.",
  "type": { "kind": "primitive", "value": "integer" },
  "required": false,
  "deprecation": {
    "since": "9.6",
    "replacement": {
      "name": "correct_option_ids",
      "id": "botapi.Poll.correct_option_ids"
    }
  },
  "formatting": [
    { "type": "bold", "range": [0, 7] },
    { "type": "bold", "range": [122, 137] }
  ]
}
```

## Version-Gated MiniApp Method

```json
{
  "id": "miniapp.Accelerometer.start",
  "name": "start",
  "description": "Starts tracking accelerometer data using params of type AccelerometerStartParams. If an optional callback parameter is provided, the callback function will be called with a Boolean indicating whether tracking was successfully started.",
  "type": { "kind": "primitive", "value": "function" },
  "bot_api_version": { "min": "8.0" },
  "mentions": [
    {
      "name": "AccelerometerStartParams",
      "id": "miniapp.AccelerometerStartParams",
      "kind": "object"
    }
  ],
  "formatting": [
    { "type": "code", "range": [97, 105] },
    { "type": "code", "range": [133, 141] },
    { "type": "code", "range": [173, 180] }
  ]
}
```

## 4. Recursive `TypeNode` System

`type` (`t`) and `returns` (`r`) use composable AST nodes that can nest arbitrarily:

- **Primitive** (`"primitive"` / `"p"`):
  - `value` (`v`): `"string"` (`"s"`), `"integer"` (`"i"`), `"float"` (`"f"`), `"boolean"` (`"b"`), or `"function"` (`"fn"`).
- **Reference** (`"reference"` / `"r"`):
  - `id` (`i`): Target entry ID (or `name` (`n`) if external/unlisted).
- **Array** (`"array"` / `"a"`):
  - `items` (`o`): Nested `TypeNode`.
- **Union** (`"union"` / `"u"`):
  - `variants` (`o`): List of `TypeNode` options.

### `TypeNode` Examples

```json
// String
{ "kind": "primitive", "value": "string" }

// MessageEntity
{ "kind": "reference", "id": "botapi.MessageEntity" }

// Array of Array of PhotoSize (2D array)
{
  "kind": "array",
  "items": {
    "kind": "array",
    "items": { "kind": "reference", "id": "botapi.PhotoSize" }
  }
}

// Array of (InputMediaAudio | InputMediaPhoto)
{
  "kind": "array",
  "items": {
    "kind": "union",
    "variants": [
      { "kind": "reference", "id": "botapi.InputMediaAudio" },
      { "kind": "reference", "id": "botapi.InputMediaPhoto" }
    ]
  }
}
```

## 5. Slicing UTF-16 `formatting` Offsets

`formatting` (`f`) offsets use **UTF-16 code units** (matching Telegram's `MessageEntity`), so emojis (> `U+FFFF`) count as length `2`:

- **JavaScript / TypeScript** (native UTF-16):
  ```js
  const slice = param.description.slice(span.range[0], span.range[1]);
  ```
- **Python** (encode/slice UTF-16-LE):
  ```python
  raw = param["description"].encode("utf-16-le")
  s, e = span["range"]
  slice_text = raw[s * 2 : e * 2].decode("utf-16-le")
  ```