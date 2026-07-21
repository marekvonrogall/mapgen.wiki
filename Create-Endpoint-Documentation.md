# Endpoint Documentation

This documentation assumes that you have already set up Nginx as a reverse proxy as described
in [3. Nginx Reverse Proxy](Installation#3-Nginx-Reverse-Proxy), so that all API endpoints are accessible via the
configured domain and routing.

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
|------------|--------|----------|---------|----------------------------|
| `settings` | object | no       | -       | Bingo configuration object |

`settings.*`

| Parameter        | Type          | Required | Default                   | Description                                                                      |
|------------------|---------------|----------|---------------------------|----------------------------------------------------------------------------------|
| `grid_size`      | integer       | no       | 5                         | Bingo board grid size                                                            |
| `game_mode`      | string        | no       | `bingo`                   | Game mode (`bingo`, `lockout`)                                                   |
| `team_count`     | integer       | no       | `teams.count` or 1        | Amount of teams playing                                                          |
| `game_version`   | string        | no       | latest (`26.1.2`)         | Minecraft Game version (`1.8.0`-`26.1.2`)                                        |
| `placement_mode` | string        | no       | `lines`                   | Item placement mode (`random`, `circular`, `flipped`)                            |
| `difficulties`   | array[string] | no       | `easy`, `medium`, `heard` | Allowed difficulties (`very easy`, `easy`, `medium`, `hard`, `very hard`, `all`) |
| `teams`          | array[object] | no       | object                    | Team configuration                                                               |
| `constraints`    | object        | no       | -                         | Generation constraints                                                           |
| `colors`         | object        | no       | -                         | Color overrides                                                                  |

> [!NOTE]
> The game mode defines your bingo experience. Players can choose between two game modes:
> - `bingo`: The normal bingo experience. First team to get a bingo wins.
> - `lockout`: Items can only be collected by one team. First team to get a bingo wins. If there are no combinations
    left to get a bingo, the team that collects the majority of items wins.
>
> The placement mode affects the board generation.
> - `lines` _(default)_: Items are placed randomly on the board. The middle item will be the hardest item on the board.
    Every row/column will feature at least one second-hardest rated item.
> - `random`: Items are placed completely randomly on the board. No consideration is given to difficulty.
> - `circular`: Items are arranged in rings. Difficulty gradient: the outermost contains easier items, the innermost
    ring the harder ones.
> - `flipped`: Items are arranged in rings. Difficulty gradient is inverted: the outermost ring contains harder items,
    the innermost ring the easier ones.

**References:** [Difficulties](Difficulties), [Constraints](Constraints)

`settings.teams.*`

| Parameter   | Type   | Required | Default | Description                    |
|-------------|--------|----------|---------|--------------------------------|
| `name`      | string | yes      | -       | Team name                      |
| `placement` | string | no       | auto    | Placement for item completion  |
| `color`     | string | no       | auto    | Team color (HEX or HTML color) |

> Default for `settings.teams`: system-generated teams if omitted. Team naming: `team_${i}`

> [!NOTE]
> The game mode `lockout` only tolerates the placement mode `full`.

`settings.constraints.*`

| Parameter                  | Type          | Required | Default | Description                                               |
|----------------------------|---------------|----------|---------|-----------------------------------------------------------|
| `max_items_per_group`      | integer       | no       | 1       | Maximum items allowed per group (0 = no limit)            |
| `max_items_per_material`   | integer       | no       | 1       | Maximum items allowed per material (0 = no limit)         |
| `max_items_per_category`   | integer       | no       | 0       | Maximum items allowed per category (0 = no limit)         |
| `difficulty_offset`        | integer       | no       | 0       | Difficulty offset for the center item on the bingo board  |
| `whitelisted_items`        | array[string] | no       | -       | List of items to include (whitelist)                      |
| `whitelisted_groups`       | array[string] | no       | -       | List of groups to include (whitelist)                     |
| `whitelisted_materials`    | array[string] | no       | -       | List of materials to include (whitelist)                  |
| `whitelisted_categories`   | array[string] | no       | -       | List of categories to include (whitelist)                 |
| `must_pass_all_whitelists` | boolean       | no       | false   | Whether an item needs to pass all or any whitelist checks |
| `blacklisted_items`        | array[string] | no       | -       | List of items to exclude (blacklist)                      |
| `blacklisted_groups`       | array[string] | no       | -       | List of groups to exclude (blacklist)                     |
| `blacklisted_materials`    | array[string] | no       | -       | List of materials to exclude (blacklist)                  |
| `blacklisted_categories`   | array[string] | no       | -       | List of categories to exclude (blacklist)                 |
| `must_pass_all_blacklists` | boolean       | no       | false   | Whether an item needs to pass all or any blacklist checks |
| `min_padding`              | integer       | no       | -       | Minimum padding between items (completion border)         |
| `max_padding`              | integer       | no       | -       | Maximum padding between items (completion border)         |
| `min_line_width`           | integer       | no       | -       | Minimum grid line width                                   |
| `max_line_width`           | integer       | no       | -       | Maximum grid line width                                   |
| `min_border_width`         | integer       | no       | -       | Minimum border width                                      |
| `max_border_width`         | integer       | no       | -       | Maximum border width                                      |
| `pixel_perfect`            | boolean       | no       | true    | Enable pixel-perfect image placement                      |
| `fill_board`               | boolean       | no       | true    | Whether the whole board needs to be used                  |
| `center_board`             | boolean       | no       | true    | Whether to center the generated content on the board      |

**References:**
[Constraints](Constraints), [Items](Items), [Categories](Categories), [Difficulties](Difficulties), [Groups](Groups), [Materials](Materials)

`settings.colors.*`

| Parameter                | Type   | Required | Default            | Description                                                   |
|--------------------------|--------|----------|--------------------|---------------------------------------------------------------|
| `background_color`       | string | no       | `#D6BE96`          | Background color (HEX or HTML color)                          |
| `outer_background_color` | string | no       | `background_color` | Background color outside a centered image (HEX or HTML color) |
| `foreground_color`       | string | no       | `#99876C`          | Foreground color (HEX or HTML color)                          |
| `line_color`             | string | no       | `foreground_color` | Grid line color (HEX or HTML color)                           |
| `border_color`           | string | no       | `foreground_color` | Border color (HEX or HTML color)                              |

> Aliases `bg_color`, `outer_bg_color` and fg_color` map to `background_color`, `outer_background_color` and `
> foreground_color` respectively.

### 4.5 Example Request

- HTTP Method: `POST`
- URL: http://api.vrmarek.me/mapgen/create
- Headers:

```http request
Content-Type: application/json
```

- Request Body

```json
{
  "settings": {
    "grid_size": 2,
    "game_mode": "lockout",
    "team_count": 3,
    "game_version": "26.1.2",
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
|-----------|--------|-------------------------------------------------|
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
| `game_mode`      | string        | Game mode (`bingo`, `lockout`)                                                   |
| `team_count`     | integer       | Amount of teams playing                                                          |
| `game_version`   | string        | Minecraft Game version (`1.8.0`-`26.1.2`)                                        |
| `placement_mode` | string        | Item placement mode (`random`, `circular`, `flipped`)                            |
| `difficulties`   | array[string] | Allowed difficulties (`very easy`, `easy`, `medium`, `hard`, `very hard`, `all`) |
| `teams`          | array[object] | Team configuration                                                               |
| `constraints`    | object        | Generation constraints                                                           |
| `colors`         | object        | Color overrides                                                                  |

**References:** [Difficulties](Difficulties), [Constraints](Constraints)

`map_raw.settings.teams.*`

| Parameter   | Type   | Description                    |
|-------------|--------|--------------------------------|
| `name`      | string | Team name                      |
| `placement` | string | Placement for item completion  |
| `color`     | string | Team color (HEX or HTML color) |

`map_raw.settings.constraints.*`

**References:** [Constraints](Constraints)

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
|--------------|---------|------------------------------------------------|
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
  "map_url": "/public/f9d0c8d0-6d12-4999-9345-6defa1eae1a2.png",
  "map_raw": {
    "settings": {
      "grid_size": 2,
      "game_mode": "lockout",
      "team_count": 3,
      "game_version": "26.1.2",
      "placement_mode": "flipped",
      "difficulties": [
        "easy",
        "medium",
        "hard"
      ],
      "teams": [
        {
          "name": "team_1",
          "placement": "full"
        },
        {
          "name": "team_2",
          "placement": "full"
        },
        {
          "name": "team_3",
          "placement": "full"
        }
      ],
      "constraints": {
        "blacklisted_groups": [
          "candles",
          "corals"
        ]
      }
    },
    "items": [
      {
        "row": 0,
        "column": 0,
        "id": "mushroom_stem",
        "name": "Mushroom Stem",
        "sprite": "sprites/mushroom_stem.png",
        "difficulty": "medium",
        "completed": {
          "team_1": false,
          "team_2": false,
          "team_3": false
        }
      },
      {
        "row": 0,
        "column": 1,
        "id": "cherry_leaves",
        "name": "Cherry Leaves",
        "sprite": "sprites/cherry_leaves.png",
        "difficulty": "easy",
        "completed": {
          "team_1": false,
          "team_2": false,
          "team_3": false
        }
      },
      {
        "row": 1,
        "column": 0,
        "id": "red_sandstone_stairs",
        "name": "Red Sandstone Stairs",
        "sprite": "sprites/red_sandstone_stairs.png",
        "difficulty": "medium",
        "completed": {
          "team_1": false,
          "team_2": false,
          "team_3": false
        }
      },
      {
        "row": 1,
        "column": 1,
        "id": "hopper_minecart",
        "name": "Minecart with Hopper",
        "sprite": "sprites/hopper_minecart.png",
        "difficulty": "easy",
        "completed": {
          "team_1": false,
          "team_2": false,
          "team_3": false
        }
      }
    ]
  }
}
```

### 4.8 Error Responses

| Status Code | Meaning               | Description                   |
|-------------|-----------------------|-------------------------------|
| 400         | Bad Request           | Missing or invalid parameters |
| 500         | Internal Server Error | Bingo map generation failed   |
