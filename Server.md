# Server API

The server API is used by the controller computer to send commands to the
turtles.

## Public Fields

Here is a brief explanation of the public fields.

- `array_size`: A table containing the `x` and `y` size of the Turmitor array.
  This value gets updated when [`TurmitorServer.get_size()`](#get_size) is
  called.

## Public Methods

Below are explanations of each public method.

### `TurmitorServer.set_modem(modem_name: string)`
- `modem_name`: The name of the modem to use for communication.

Sets the modem to use for communication.

This method also opens the error channel and turtle reply channel on the modem.

> [!IMPORTANT]
> This method must be called before any other methods are called.

### `TurmitorServer.restart(shutdown_batch_size: number, shutdown_batch_time: number, startup_batch_size: number, startup_batch_time: number)`
- `shutdown_batch_size`: The number of turtles to shut down at a time.
- `shutdown_batch_time`: The time to wait between each batch of turtles when
  shutting down.
- `startup_batch_size`: The number of turtles to start up at a time.
- `startup_batch_time`: The time to wait between each batch of turtles when
  starting up.

A shorthand for calling [`TurmitorServer.shutdown()`](#shutdown) and then
[`TurmitorServer.startup()`](#startup) with the given parameters.

### `TurmitorServer.shutdown(batch_size: number, batch_time: number)`
- `batch_size`: The number of turtles to shut down at a time.
- `batch_time`: The time to wait between each batch of turtles when shutting
  down.

Shuts down all turtles in the Turmitor array in batches. Useful for stopping
huge lag spikes when a thousand turtles all shut down at once.

### `TurmitorServer.startup(batch_size: number, batch_time: number)`
- `batch_size`: The number of turtles to start up at a time.
- `batch_time`: The time to wait between each batch of turtles when starting up.

Starts up all turtles in the Turmitor array in batches. Useful for stopping
huge lag spikes when a thousand turtles all start up at once.

### `TurmitorServer.clear(color: number)`
- `color`: The color that each turtle should place.

Sends a clear command to all turtles with the given color.

### `TurmitorServer.reset()`

Sends a reset command to all turtles. The turtles will wipe all their position
data and shut down. This is useful if you are resizing your Turmitor array.

### `TurmitorServer.set_character(term_x: number, term_y: number, fg: number, bg: number, char: string)`
- `term_x`: The x position of the character.
- `term_y`: The y position of the character.
- `fg`: The foreground color of the character.
- `bg`: The background color of the character.
- `char`: The character to display.

Sends an order to the turtles at the given character position to draw the
specified character with the specified colors.

### `TurmitorServer.set_pixel(x: number, y: number, color: number)`
- `x`: The x position of the pixel.
- `y`: The y position of the pixel.
- `color`: The color of the pixel.

Sends an order to the turtle at the given pixel position to draw the specified
color.

### `TurmitorServer.set_pixels(pixels: table)`
- `pixels`: A table of pixel positions and colors, with fields `x`, `y`, and
  `color` (like in [`TurmitorServer.set_pixel()`](#set_pixel)).

Sends an order to the turtles at the given pixel positions to draw the specified
colors. Useful for larger pixel operations (i.e: sprites).

### `TurmitorServer.get_size(max_time: number?): number, number`
- `max_time`: The maximum time to wait for a response from the turtles.

Requests the size of the Turmitor array from the turtles. Returns the size as
seperate values. On a failure, returns `0, 0`.

### `TurmitorServer.get_size_cached(): number, number`

Returns the cached size of the Turmitor array (from the last call to
[`TurmitorServer.get_size()`](#get_size)). If no size has been cached, returns
`0, 0`.

### `TurmitorServer.listen_for_errors()`

Listens for errors from the turtles. This method is meant to be ran in parallel
with your main program. You do not explicitly NEED to run it, but it will make
debugging any errors with the array much easier, as errors will be logged on the
controller computer.

### `TurmitorServer.steal_items()`

Steals all the items from the turtles. This is useful for debugging purposes.

### `TurmitorServer.get_terminal_interface(): table`

> [!WARNING]
> Currently, this method is `TurmitorServer.get_redirect()`. This method will be
> changing name in the next update.

Returns a terminal object that can be used with windows or `term.redirect()`.

This redirect object has all of the same methods as those described in the
[CC:Tweaked Window documentation page](https://tweaked.cc/module/window.html#ty:Window),
however, it is missing the following methods:

- `setPaletteColor`/`setPaletteColour` : Palette cannot be changed.
- `getPaletteColor`/`getPaletteColour` : Palette cannot be changed. I may
  implement this and have it return the block for the specified color in future.
- `getLine` : Not yet implemented.
- `restoreCursor` : No terminal exists "above" this object.
- `getPosition` : No terminal exists "above" this object.
- `reposition` : No terminal exists "above" this object.

> [!NOTE]
> The returned redirect object has its visibility set to `false` by default. You
> must either call `redraw()` when you want to update the screen manually, or
> call `setVisible(true)` to have it automatically update the screen.
>
> It is more efficient to redraw manually, but it is convenient to have it
> automatically update the screen.

### `TurmitorServer.get_graphical_interface(): table`

> [!WARNING]
> This method is not yet implemented. It will be implemented in the next update.
> Because of this, the below methods may not be accurate upon release.

Returns an object that is designed for graphical use. This object has the
following methods:

- `setPixel(x: number, y: number, color: number): nil`
- `setPixels(pixels: table): nil`
- `addSprite(sprite_file: string): Sprite`

## Developing for Turmitor

If you are developing specifically for Turmitor, there are a few things that can
help out a lot, or reduce lag.

### A basic code setup for Turmitor

```lua
-- Update the package path so that we can find the libraries required.
package.path = package.path .. ";lib/?.lua;lib/?/init.lua"

-- Optional if you want verbose logging:
-- local logging = require "logging"
-- logging.set_level(logging.LOG_LEVEL.DEBUG)

-- import the TurmitorServer library
local TurmitorServer = require "turmitor_server"

TurmitorServer.set_modem("bottom") -- or whatever side of the controller the modem is on

-- Get the redirect object
local turm = TurmitorServer.get_terminal_interface()

-- Use it however you wish!
turm.setCursorPos(1, 1)
turm.write("Hello world!")
turm.redraw()
```

### 1. Automatic updating is resource intensive

By default, Turmitor windows do not automatically update. This is because
updating the screen is a very resource-intensive operation, especially if you
are spamming many updates in a short period of time. **Especially** be careful
with clearing the entire screen. This is the most resource-intensive operation,
as it requires every turtle to "wake up" and change the block placed in front of
them.

Turmitor windows are double buffered, which means that it knows what the screen
should look like, and what it currently looks like. When you call `redraw()`, it
will only update the characters that have changed. This is much more efficient
than clearing then redrawing the entire screen.

To be clear, you *can* clear the screen and fully redraw everything efficiently
if automatic updating is disabled and you call `redraw()` after you are done,
but if automatic updating is enabled, it will first send the full clear command,
then all of the seperate drawing commands one-by-one, which is very inefficient.
The 'flickering' effect some programs get on monitors may be amplified by this.

### 2. Log turtle errors

If you are developing a program for Turmitor, it is a good idea to run
`TurmitorServer.listen_for_errors()` in parallel with your main program. This
will log any errors that the turtles send back to the controller computer, and
can be very helpful in debugging.

The server library does not automatically save logs, so you should wrap your
program in a pcall and log the error if one occurs:

```lua
-- The above setup code, with logging required

local function your_main_function()
  -- Your main program/loop here
end

-- Run your program and listen for errors, pcalled so we can catch the error.
local ok, err = pcall(function()
  parallel.waitForAny(
    your_main_function,
    TurmitorServer.listen_for_errors
  )
end)

-- Catch the error, log it, then dump the log to a file.
if not ok then
  logging.create_context("your_program_name").error(err)
  logging.dump_log("log.txt")
end
```

### 3. There *is* a (very basic, currently) "graphics mode"

You can use the `TurmitorServer.set_pixel` and `TurmitorServer.set_pixels`
methods to draw individual pixels or sprites on the screen. I know this is a
very basic system currently, but I do plan on expanding it with a dedicated
window-like object that does buffering and everything for you (as well as some
more advanced drawing commands -- lines, shapes, sprites, subwindows, etc).

> [!NOTE]
> The graphics methods and the text methods do not have any awareness of
> each-other. You can use them together, but they will overwrite each-other.