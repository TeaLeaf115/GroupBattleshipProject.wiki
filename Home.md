# Documentation

## `public SpriteSheetReader(String fileName, int tileWidth, int tileHeight)`

 * **Parameters:**
   * `fileName` — the image file path/name
   * `rows` — the amount of rows in the sprite sheet
   * `cols` — the amount of columns in the sprite sheet
   * `width` — the width of each sprite
   * `height` — the height of each sprite

## `public BufferedImage[] spriteSheetToArray() throws IOException`

Turns a sprite sheet into an array of each sprite.

 * **Returns:** a BufferedImage[] array of each sprite from the sprite sheet going from left to right.
 * **Exceptions:** `IOException` — Signals that an I/O exception has occurred.