# Minecraft Bingo Board Generator

`mapgen` is a versatile tool for creating 128x128px bingo boards for the Minecraft Bingo game mode.
With full control over board layout, difficulty, team configuration, colors, and various other constraints,
mapgen lets you design highly customized bingo challenges for any scenario.

> [!WARNING]
> This wiki is a work in progress.
> Some features, endpoints, and instructions may be incomplete or subject to change.

***

## Features

- **Dynamic board generation:** Create boards with custom grid sizes, difficulties, and flexible game modes.
- **Item tracking & Bingo detection:** Mark items as completed and detect winning lines. Supports 1-4 teams.
- **Extensive customization & Color control:** ...borders, line widths, spacing, pixel-perfect layouts, colors, you name
  it!
- **Visual & raw output:** Receive boards as 128x128px images and their raw JSON for deeper integration or automation.

## How It Works

- **Create a board:** Send a POST request to the `create` endpoint with your desired settings, including grid size,
  difficulties, teams, colors, and constraints.
- **Update Progress:** Use the `update` endpoint to mark items as completed, track team progress, and automatically
  detect winning lines.
- **Render & Play:** Receive updated board images (128x128px) showing completed items and bingo wins, or use the raw
  JSON for advanced integration.

![mapgen example boards](https://github.com/marekvonrogall/mapgen/blob/main/assets/mapgen_demo_512x512.gif)

***

### Resources

* **[1. Quick Start](Installation#1-Quick-Start)**
    * [1.1 Pull Docker Images](Installation#11-Pull-Docker-Images)
    * [1.2 Minimal Docker Compose Configuration](Installation#12-Minimal-Docker-Compose-Configuration)
    * [1.3 Starting the Stack](Installation#13-Starting-the-Stack)
    * [1.4 Accessing the API](Installation#14-Accessing-the-API)
* **[2. Advanced Configuration](Installation#2-Advanced-Configuration)**
    * [2.1 Environment Variables](Installation#21-Environment-Variables)
    * [2.2 Full Docker Compose Configuration](Installation#22-Full-Docker-Compose-Configuration)
* **[3. Nginx Reverse Proxy](Installation#3-Nginx-Reverse-Proxy)**
    * [3.1 Configuration](Installation#31-Configuration)
    * [3.2 Optional HTTPS Setup](Installation#32-Optional-HTTPS-Setup)
    * [3.3 Accessing the API](Installation#33-Accessing-the-API)

* **[4. Creating a bingo board](Create-Endpoint-Documentation#4-Creating-a-Bingo-Board)**
    * [4.1 `Create`-Endpoint](Create-Endpoint-Documentation#41-Create-Endpoint)
    * [4.2 Description](Create-Endpoint-Documentation#42-Description)
    * [4.3 Headers](Create-Endpoint-Documentation#43-Headers)
    * [4.4 Request Body Parameters](Create-Endpoint-Documentation#44-Request-Body-Parameters)
    * [4.5 Example Request](Create-Endpoint-Documentation#45-Example-Request)
    * [4.6 Response Body Parameters](Create-Endpoint-Documentation#46-Response-Body-Parameters)
    * [4.7 Example Response](Create-Endpoint-Documentation#47-Example-Response)
    * [4.8 Error Responses](Create-Endpoint-Documentation#48-Error-Responses)
* **[5. Updating a bingo board](Update-Endpoint-Documentation#5-Updating-a-Bingo-Board)**
    * [5.1 `Update`-Endpoint](Update-Endpoint-Documentation#51-Update-Endpoint)
    * [5.2 Description](Update-Endpoint-Documentation#52-Description)
    * [5.3 Headers](Update-Endpoint-Documentation#53-Headers)
    * [5.4 Request Body Parameters](Update-Endpoint-Documentation#54-Request-Body-Parameters)
    * [5.5 Example Request](Update-Endpoint-Documentation#55-Example-Request)
    * [5.6 Response Body Parameters](Update-Endpoint-Documentation#56-Response-Body-Parameters)
    * [5.7 Example Response](Update-Endpoint-Documentation#57-Example-Response)
    * [5.8 Error Responses](Update-Endpoint-Documentation#58-Error-Responses)

* **[6. Live Demonstration](https://vrmarek.me/#mapgen-demo)**
