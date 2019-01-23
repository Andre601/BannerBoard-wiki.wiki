BannerBoard comes with several build-in renderers, to change your banners and make them more unique!  
This wiki shows a list of the available ones, what they can and also what they can't do!

**Note**: In all our examples can we assume an image with the following configuration:
```yaml
  '1':
    internal:
      frames:
      - world_0.0_20.0_0.0_0.0_0.0
      - world_1.0_20.0_0.0_0.0_0.0
```

## `IMAGE`
Usage:
```yaml
    configurable:
      renderers:
      - IMAGE -src YourImage.png
```
Renders an image, which is stored in `/plugins/BannerBoard/images`  
The image-name is case sensitive.

Option: | Descriptions:                                  | Available option(s):  |
------- | ---------------------------------------------- | --------------------- |
`-src`  | Name of the source-image (with file extension) | Any possible filename |

----
## `LIVEIMG`
Usage:
```yaml
    configurable:
      renderers:
      - LIVEIMG -url https://example.com/image.png
```
Loads an image from a url.

Option:    | Descriptions:                                  | Available option(s):        |
---------- | ---------------------------------------------- | --------------------------- |
`-url`     | The url to get the image from                  | valid http/https url        |
`-xOffset` | The x offset of the image                      | positive or negative number |
`-yOffset` | The y offset of the image                      | positive or negative number |
`-width`   | Width of the image                             | positive number (>= 1)      |
`-height`  | Height of the image                            | positive number (>= 1)      |

----
## `SKIN`
Usage:
```yaml
    configurable:
      renderers:
      - SKIN -src YourImage.png
```
Renders the skin of the player viewing the banner.

Option:    | Descriptions:             | Available option(s):        |
---------- | ------------------------- | --------------------------- |
`-type`    | Type of skin              | `HEAD`, `3DHEAD`            |
`-xOffset` | The x offset of the image | positive or negative number |
`-yOffset` | The y offset of the image | positive or negative number |
`-width`   | Width of the image        | positive number (>= 1)      |
`-height`  | Height of the image       | positive number (>= 1)      |

----
## `TEXT`
Usage:
```yaml
    configurable:
      renderers:
      - TEXT -text Hello there!
```
Puts a text on your banner.  
BannerBoard can use the fonts, that are available on your server and those inside `/plugins/BannerBoard/fonts`

Option:            | Descriptions:                         | Available option(s):               |
------------------ | ------------------------------------- | ---------------------------------- |
`-text`            | Message to be displayed               | Any valid text                     |
`-xOffset`         | The x offset of the text              | positive or negative number        |
`-yOffset`         | The y offset of the text              | positive or negative number        |
`-size`            | Font-size                             | positive number (>= 1)             |
`-font`            | Type of font to be used               | Available font                     |
`-color`           | Font color                            | R, G and B value (ex: 255,255,255) |
`-strokeColor`     | Color of stroke (outline)             | R, G and B value (ex: 255,255,255) |
`-strokeThickness` | The thickness of the stroke (outline) | positive number (>= 0)             |

## `COLOR`
Usage:
```yaml
    configurable:
      renderers:
      - COLOR -color 255,0,0,0
```
Sets the color for the banner.  
You can set a optional  `-permission`to let only specific groups/users see this color.

Option:            | Descriptions:                         | Available option(s):               |
------------------ | ------------------------------------- | ---------------------------------- |
`-color`           | The color set as RGB or RGB value     | comma-seperated numbers from 0-255 |
`-permission`      | The permission to see this color      | Any valid permission               |