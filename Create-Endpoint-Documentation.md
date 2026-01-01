# Endpoint Documentation

This documentation assumes that you have already set up Nginx as a reverse proxy as described in [3. Nginx Reverse Proxy](Installation#3-Nginx-Reverse-Proxy), so that all API endpoints are accessible via the configured domain and routing.

## 4. Creating a Bingo Board

### 4.1 `Create`-Endpoint

```http request
POST /create
```

### 4.2 Description

Creates a bingo map, returns the map as JSON and rendered image.

### 4.3 Headers

```http request
Content-Type: application/json
```

### 4.4 Request Body Parameters

| Parameter  | Type   | Required | Default | Description                |
| ---------- | ------ |----------| ------- | -------------------------- |
| `settings` | object | no       | -       | Bingo configuration object |

`settings.*`

| Parameter        | Type          | Required | Default                   | Description                                                                      |
|------------------|---------------|----------|---------------------------|----------------------------------------------------------------------------------|
| `grid_size`      | integer       | no       | 5                         | Bingo board grid size                                                            |
| `game_mode`      | string        | no       | `1P`                      | Game mode (`1P`, `2P`, `3P`, `4P`)                                               |
| `game_version`   | string        | no       | latest (`1.21.10`)        | Minecraft Game version (`1.8.0`-`1.21.10`)                                       |
| `placement_mode` | string        | no       | `circular`                | Item placement mode (`random`, `circular`, `flipped`)                            |
| `difficulties`   | array[string] | no       | `easy`, `medium`, `heard` | Allowed difficulties (`very easy`, `easy`, `medium`, `hard`, `very hard`, `all`) |
| `teams`          | array[object] | no       | object                    | Team configuration                                                               |
| `constraints`    | object        | no       | -                         | Generation constraints                                                           |
| `colors`         | object        | no       | -                         | Color overrides                                                                  |

> [!NOTE]
> The game mode defines the way items are placed on a board.
> - `random`: Items are placed completely randomly on the board. No consideration is given to difficulty.
> - `circular`: Items are arranged in rings. Difficulty gradient: the outermost contains easier items, the innermost ring the harder ones. The center item will be one difficulty level harder than the hardest input difficulty.
> - `flipped`: Items are arranged in rings. Difficulty gradient is inverted: the outermost ring contains harder items, the innermost ring the easier ones. The center item will be one difficulty level easier than the easiest input difficulty.

**References:** [Constraints](Constraints)

`settings.teams.*`

| Parameter   | Type   | Required | Default | Description                     |
| ----------- | ------ | -------- | ------- |---------------------------------|
| `name`      | string | yes      | -       | Team name                       |
| `placement` | string | no       | auto    | Placement for item completion   |
| `color`     | string | no       | auto    | Team color (HEX or HTML color)  |

> Default for `settings.teams`: system-generated teams if omitted. Team naming: `team_${i}`

`settings.constraints.*`

| Parameter                  | Type          | Required | Default | Description                                          |
|----------------------------|---------------|----------|---------|------------------------------------------------------|
| `max_items_per_group`      | integer       | no       | 1       | Maximum items allowed per group (0 = no limit)       |
| `max_items_per_material`   | integer       | no       | 1       | Maximum items allowed per material (0 = no limit)    |
| `max_items_per_category`   | integer       | no       | 0       | Maximum items allowed per category (0 = no limit)    |
| `whitelisted_items`        | array[string] | no       | -       | List of items to include (whitelist)                 |
| `whitelisted_groups`       | array[string] | no       | -       | List of groups to include (whitelist)                |
| `whitelisted_materials`    | array[string] | no       | -       | List of materials to include (whitelist)             |
| `whitelisted_categories`   | array[string] | no       | -       | List of categories to include (whitelist)            |
| `must_pass_all_whitelists` | boolean       | no       | false   | Whether an item needs to pass all whitelist checks   |
| `blacklisted_items`        | array[string] | no       | -       | List of items to exclude (blacklist)                 |
| `blacklisted_groups`       | array[string] | no       | -       | List of groups to exclude (blacklist)                |
| `blacklisted_materials`    | array[string] | no       | -       | List of materials to exclude (blacklist)             |
| `blacklisted_categories`   | array[string] | no       | -       | List of categories to exclude (blacklist)            |
| `min_padding`              | integer       | no       | -       | Minimum padding between items (completion border)    |
| `max_padding`              | integer       | no       | -       | Maximum padding between items (completion border)    |
| `min_line_width`           | integer       | no       | -       | Minimum grid line width                              |
| `max_line_width`           | integer       | no       | -       | Maximum grid line width                              |
| `min_border_width`         | integer       | no       | -       | Minimum border width                                 |
| `max_border_width`         | integer       | no       | -       | Maximum border width                                 |
| `pixel_perfect`            | boolean       | no       | true    | Enable pixel-perfect image placement                 |
| `fill_board`               | boolean       | no       | true    | Whether the whole board needs to be used             |
| `center_board`             | boolean       | no       | true    | Whether to center the generated content on the board |

**References:** [Constraints](Constraints), [Items](Items), [Categories](Categories), [Groups](Groups), [Materials](Materials)

`settings.colors.*`

| Parameter                | Type   | Required | Default            | Description                                                   |
|--------------------------|--------|----------|--------------------|---------------------------------------------------------------|
| `background_color`       | string | no       | `#D6BE96`          | Background color (HEX or HTML color)                          |
| `outer_background_color` | string | no       | `background_color` | Background color outside a centered image (HEX or HTML color) |
| `foreground_color`       | string | no       | `#99876C`          | Foreground color (HEX or HTML color)                          |
| `line_color`             | string | no       | `foreground_color` | Grid line color (HEX or HTML color)                           |
| `border_color`           | string | no       | `foreground_color` | Border color (HEX or HTML color)                              |

> Aliases `bg_color`, `outer_bg_color` and fg_color` map to `background_color`, `outer_background_color` and `foreground_color` respectively.

### 4.5 Example Request

- HTTP Method: `POST`
- URL: http://api.vrmarek.me/create
- Headers: 
```http request
Content-Type: application/json
```
- Request Body
```json
{
  "settings": {
    "grid_size": 2,
    "game_mode": "3P",
    "game_version": "1.21.10",
    "placement_mode": "flipped",
    "difficulties": [
      "easy",
      "medium",
      "hard"
    ],
    "constraints": {
      "blacklisted_groups": [
        "candles",
        "corals"
      ]
    }
  }
}
```

### 4.6 Response Body Parameters

| Field     | Type   | Description                                     |
| --------- | ------ | ----------------------------------------------- |
| `map_url` | string | Public URL to the generated bingo map image     |
| `map_raw` | object | Raw bingo map data including settings and items |

`map_raw`

| Parameter  | Type   | Description                            |
|------------|--------|----------------------------------------|
| `settings` | object | Bingo configuration object             |
| `items`    | object | Generated item data of the bingo board |

**References:** [Items](Items)

`map_raw.settings.*`

| Parameter        | Type          | Description                                                                      |
|------------------|---------------|----------------------------------------------------------------------------------|
| `grid_size`      | integer       | Bingo board grid size                                                            |
| `game_mode`      | string        | Game mode (`1P`, `2P`, `3P`, `4P`)                                               |
| `game_version`   | string        | Minecraft Game version (`1.8.0`-`1.21.10`)                                       |
| `placement_mode` | string        | Item placement mode (`random`, `circular`, `flipped`)                            |
| `difficulties`   | array[string] | Allowed difficulties (`very easy`, `easy`, `medium`, `hard`, `very hard`, `all`) |
| `teams`          | array[object] | Team configuration                                                               |
| `constraints`    | object        | Generation constraints                                                           |
| `colors`         | object        | Color overrides                                                                  |

**References:** [Constraints](Constraints)

`map_raw.settings.teams.*`

| Parameter   | Type   | Description                     |
| ----------- | ------ |---------------------------------|
| `name`      | string | Team name                       |
| `placement` | string | Placement for item completion   |
| `color`     | string | Team color (HEX or HTML color)  |

`map_raw.settings.constraints.*`

| Parameter                  | Type          | Description                                          |
|----------------------------|---------------|------------------------------------------------------|
| `max_items_per_group`      | integer       | Maximum items allowed per group                      |
| `max_items_per_material`   | integer       | Maximum items allowed per material                   |
| `max_items_per_category`   | integer       | Maximum items allowed per category                   |
| `whitelisted_items`        | array[string] | List of items to include (whitelist)                 |
| `whitelisted_groups`       | array[string] | List of groups to include (whitelist)                |
| `whitelisted_materials`    | array[string] | List of materials to include (whitelist)             |
| `whitelisted_categories`   | array[string] | List of categories to include (whitelist)            |
| `must_pass_all_whitelists` | boolean       | Whether an item needs to pass all whitelist checks   |
| `blacklisted_items`        | array[string] | List of items to exclude (blacklist)                 |
| `blacklisted_groups`       | array[string] | List of groups to exclude (blacklist)                |
| `blacklisted_materials`    | array[string] | List of materials to exclude (blacklist)             |
| `blacklisted_categories`   | array[string] | List of categories to exclude (blacklist)            |
| `min_padding`              | integer       | Minimum padding between items (completion border)    |
| `max_padding`              | integer       | Maximum padding between items (completion border)    |
| `min_line_width`           | integer       | Minimum grid line width                              |
| `max_line_width`           | integer       | Maximum grid line width                              |
| `min_border_width`         | integer       | Minimum border width                                 |
| `max_border_width`         | integer       | Maximum border width                                 |
| `pixel_perfect`            | boolean       | Enable pixel-perfect image placement                 |
| `fill_board`               | boolean       | Whether the whole board needs to be used             |
| `center_board`             | boolean       | Whether to center the generated content on the board |

**References:** [Constraints](Constraints), [Items](Items), [Categories](Categories), [Groups](Groups), [Materials](Materials)

`map_raw.settings.colors.*`

| Parameter                | Type   | Description                                                   |
|--------------------------|--------|---------------------------------------------------------------|
| `background_color`       | string | Background color (HEX or HTML color)                          |
| `outer_background_color` | string | Background color outside a centered image (HEX or HTML color) |
| `foreground_color`       | string | Foreground color (HEX or HTML color)                          |
| `line_color`             | string | Grid line color (HEX or HTML color)                           |
| `border_color`           | string | Border color (HEX or HTML color)                              |

`map_raw.items.*`

| Field        | Type    | Description                                    |
|--------------| ------- | ---------------------------------------------- |
| `row`        | integer | Row index of the item on the board             |
| `column`     | integer | Column index of the item on the board          |
| `id`         | string  | Unique item identifier                         |
| `name`       | string  | Display name of the item                       |
| `sprite`     | string  | Path to item sprite image                      |
| `difficulty` | string  | Difficulty level of the item                   |
| `completed`  | object  | Completion status per team (`team_name: bool`) |

**References:** [Items](Items)


`map_raw.items.completed.*`

| Field          | Type    | Description                                   |
|----------------|---------|-----------------------------------------------|
| `${team_name}` | boolean | Marks an item as collected by a specific team |


### 4.7 Example Response

**Success Response (200 OK)**

```json
{
  "map_url": "/public/c6d9b428-1795-44ce-90b1-4d050e43140d.png",
  "map_raw": {
    "settings": {
      "grid_size": 2,
      "game_mode": "3P",
      "game_version": "1.20.4",
      "placement_mode": "flipped",
      "difficulties": [ "easy", "medium", "hard" ],
      "teams": [
        { "name": "team_1", "placement": "bottom" },
        { "name": "team_2", "placement": "top-left" },
        { "name": "team_3", "placement": "top-right" }
      ],
      "constraints": { "blacklisted_groups": ["candles", "corals"] }
    },
    "items": [
      {
        "row": 0,
        "column": 0,
        "id": "cocoa_beans",
        "name": "Cocoa Beans",
        "sprite": "sprites/cocoa_beans.png",
        "difficulty": "easy",
        "completed": { "team_1": false, "team_2": false, "team_3": false }
      },
      {
        "row": 0,
        "column": 1,
        "id": "crimson_fence_gate",
        "name": "Crimson Fence Gate",
        "sprite": "sprites/crimson_fence_gate.png",
        "difficulty": "medium",
        "completed": { "team_1": false, "team_2": false, "team_3": false }
      },
      {
        "row": 1,
        "column": 0,
        "id": "blade_pottery_sherd",
        "name": "Blade Pottery Sherd",
        "sprite": "sprites/blade_pottery_sherd.png",
        "difficulty": "hard",
        "completed": { "team_1": false, "team_2": false, "team_3": false }
      },
      {
        "row": 1,
        "column": 1,
        "id": "cobblestone",
        "name": "Cobblestone",
        "sprite": "sprites/cobblestone.png",
        "difficulty": "very easy",
        "completed": { "team_1": false, "team_2": false, "team_3": false }
      }
    ]
  }
}
```

### 4.8 Error Responses

| Status Code | Meaning               | Description                   |
| ----------- |-----------------------| ----------------------------- |
| 400         | Bad Request           | Missing or invalid parameters |
| 500         | Internal Server Error | Bingo map generation failed   |
