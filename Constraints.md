# Constraints

A detailed overview of the available constraints.

Constraints either affect the **selection of items** or the **appearance of the map**.
Using constraints is **optional**.

### Functional Constraints

##### `max_items_per_category`:

- **Description:**
  Defines the max amount of items generated on a board that belong to the same category.
  Disabled by setting the constraint to 0.
- **Type:** Integer
- **Default:** 0

**References:** [Items](Items), [Categories](Categories)

##### `max_items_per_group`:

- **Description:**
  Defines the max amount of items generated on a board that belong to the same group.
  Disabled by setting the constraint to 0.
- **Type:** Integer
- **Default:** 1

**References:** [Items](Items), [Groups](Groups)

##### `max_items_per_material`:

- **Description:**
  Defines the max amount of items generated on a board that belong to the same material.
  Disabled by setting the constraint to 0.
- **Type:** Integer
- **Default:** 1

**References:** [Items](Items), [Materials](Materials)

#### `difficulty_offset`:

- **Description:**
  Difficulty offset for the center item on the bingo board.
  Must be in the range of available difficulties (-6 to 6).
  Applicable for placement modes: `circular`, `flipped`, `lines`.
- **Type:** Integer
- **Default:** 0

**References:** [Items](Items), [Difficulties](Difficulties)

##### `whitelisted_items`:

- **Description:**
  Specifies a list of item IDs or names that are allowed to be selected.
  If defined, only items present in this list may be used during generation.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items)

#### `whitelisted_categories`:

- **Description:**
  Specifies a list of categories that are allowed to be selected.
  Only items belonging to one of these categories may be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Categories](Categories)

#### `whitelisted_groups`:

- **Description:**
  Specifies a list of groups that are allowed to be selected.
  Only items belonging to one of these groups may be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Groups](Groups)

#### `whitelisted_materials`:

- **Description:**
  Specifies a list of materials that are allowed to be selected.
  Only items made from one of these materials may be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Materials](Materials)

#### `must_pass_all_whitelists`:

- **Description:**
  Determines how multiple whitelist constraints are combined.
    * If `false`, an item may pass **any** whitelist to be included.
    * If `true`, an item must pass **all** defined whitelists to be included.
- **Type:** Boolean
- **Default:** `false`

#### `blacklisted_items`:

- **Description:**
  Specifies a list of item IDs or names that are explicitly excluded from selection.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items)

#### `blacklisted_categories`:

- **Description:**
  Specifies a list of categories that are excluded from selection.
  Items belonging to these categories will never be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Categories](Categories)

#### `blacklisted_groups`:

- **Description:**
  Specifies a list of groups that are excluded from selection.
  Items belonging to these groups will never be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Groups](Groups)

#### `blacklisted_materials`:

- **Description:**
  Specifies a list of materials that are excluded from selection.
  Items made from these materials will never be used.
- **Type:** Array[string]
- **Default:** *Not set*

**References:** [Items](Items), [Materials](Materials)

#### `must_pass_all_blacklists`:

- **Description:**
  Determines how multiple blacklist constraints are combined.
    * If `false`, an item may pass **any** blacklist to be excluded.
    * If `true`, an item must pass **all** defined blacklists to be excluded.
- **Type:** Boolean
- **Default:** `false`

### Visual Constraints

#### `min_padding`:

- **Description:**
  Defines the minimum amount of padding between an item and the grid lines on the board.
  The available padding also defines the width when drawing the completion status of an item.
- **Type:** Integer
- **Default:** *Not set*

#### `max_padding`:

- **Description:**
  Defines the maximum amount of padding between an item and the grid lines on the board.
  The available padding also defines the width when drawing the completion status of an item.
- **Type:** Integer
- **Default:** *Not set*

#### `min_line_width`:

- **Description:**
  Defines the minimum width of grid lines. Grid lines visually separate the board in rows and columns.
- **Type:** Integer
- **Default:** *Not set*

#### `max_line_width`:

- **Description:**
  Defines the maximum width of grid lines. Grid lines visually separate the board in rows and columns.
- **Type:** Integer
- **Default:** *Not set*

#### `min_border_width`:

- **Description:**
  Defines the minimum width of the image's border.
- **Type:** Integer
- **Default:** *Not set*

#### `max_border_width`:

- **Description:**
  Defines the maximum width of the image's border.
- **Type:** Integer
- **Default:** *Not set*

#### `pixel_perfect`:

- **Description:**
  Ensures images are positioned on whole-pixel coordinates, preventing placement on fractional positions.
  If disabled, images may render at sub-pixel positions, potentially causing distortion.
- **Type:** Boolean
- **Default:** `true`

#### `fill_board`:

- **Description:**
  Determines whether generated content must fill the entire board.
  If `false`, only part of the board will be filled.
- **Type:** Boolean
- **Default:** `true`

#### `center_board`:

- **Description:**
  Determines whether the generated content is centered on the board.
  Useful if `fill_board` has been set to `false`.
- **Type:** Boolean
- **Default:** `true`
