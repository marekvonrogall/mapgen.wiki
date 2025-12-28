## Minecraft Bingo Board Generator

`mapgen` is a versatile tool for creating 128x128px bingo boards for the Minecraft Bingo game mode.
With full control over board layout, difficulty, team configuration, colors, and various other constraints,
mapgen lets you design highly customized bingo challenges for any scenario.

> [!WARNING]
> This wiki is a work in progress. 
> Some features, endpoints, and instructions may be incomplete or subject to change.

***

### Features

 - **Dynamic board generation:** Create boards with custom grid sizes, difficulties, and flexible game modes.
 - **Item tracking & Bingo detection:** Mark items as completed and detect winning lines. Supports 1-4 teams.
 - **Extensive customization & Color control:** ...borders, line widths, spacing, pixel-perfect layouts, colors, you name it!
 - **Visual & raw output:** Receive boards as 128x128px images and their raw JSON for deeper integration or automation.

### How It Works

- **Create a board:** Send a POST request to the `create` endpoint with your desired settings, including grid size, difficulties, teams, colors, and constraints.
- **Update Progress:** Use the `update` endpoint to mark items as completed, track team progress, and automatically detect winning lines.
- **Render & Play:** Receive updated board images (128x128px) showing completed items and bingo wins, or use the raw JSON for advanced integration.

***

### Resources

* **[Installation](Installation)**
  * Docker


* **[Endpoint Documentation](EndpointDocumentation)**
  * Creating a bingo board
    * Essentials & Basic Customization
    * Advanced Constraints
  * Updating a bingo board


* **[Examples](Examples)**
* **[Demonstration](https://vrmarek.me/#mapgen-demo)**
