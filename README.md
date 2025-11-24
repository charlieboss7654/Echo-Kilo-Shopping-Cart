# EKS Shopping Carts

A simple, standalone shopping cart system for FiveM that lets players grab, push, ride, and launch base-game shopping carts using `ox_target`.

## Features

- Third-eye a base game shopping cart to:
  - Grab and push it with a proper push animation.
  - Sit inside it with a seated animation.
- Press `X` to:
  - Let go of the cart while pushing.
  - Get out of the cart when seated (you are placed next to the cart, not inside it).
- Hold `Shift + X` while pushing to launch the cart forward.
  - Works both with an empty cart and with a seated player (they stay in the cart).
- Collisions are disabled while pushing for smooth movement, then restored when you let go or exit.
- Only one player can sit in a cart at a time.
- Standalone: no framework or job dependencies.

## Requirements

- `ox_target`

## Installation

1. Place the resource in your `resources` folder, for example:

   resources/
     [eks]/
       EKS_ShoppingCart/

2. In `server.cfg`:

   ensure ox_target
   ensure EKS_ShoppingCart

## Usage

* Look at a shopping cart and use your third-eye (`ox_target`):

  * Select **Grab Cart** to start pushing.
  * Select **Sit in Cart** to sit inside.
* Controls:

  * `X`   let go of the cart or get out of it.
  * `Shift + X`   launch the cart forward while pushing.

## Configuration

Edit `config.lua` to adjust:

* `Config.CartModels`   which cart models are interactable.
* `Config.PushOffset`   cart position relative to the player when pushing.
* `Config.SitOffset` and `Config.SitHeadingOffset`   seating position/orientation.
* `Config.PushAnim` / `Config.SitAnim`   animations for pushing and sitting.
* `Config.LaunchSpeed`   speed when launching a cart.
* `Config.ShowHelpEvery`   duration of help text hints.

## Support

For support, customisation, or bug reports, please join the EKS Discord and open a ticket:

https://discord.gg/busQ9w6dqa
