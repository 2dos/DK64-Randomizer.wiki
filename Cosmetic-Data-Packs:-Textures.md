# Texture Formats
This article covers the texture portion of creating cosmetic data packs. As outlined in the primary article, textures need to be placed in the textures directory in the cosmetic data pack. Textures are only supported in v4.0+ of the randomizer.

## Generic Practices
- Only `.png` files work. All other image formats are not supported yet.
- If you place multiple images in a folder, the randomizer will pick a random one upon each generator. If you want a specific image to be selected, then ensure that only 1 image is in the folder.

## Transition Images

All transitions that get placed into your pack need to be edited with the [Transition Editor](https://theballaam96.github.io/transition_editor.html), as this correctly handles various intricacies of the transitions.

Transitions need to be placed in the `textures/transitions/` directory. All transitions that are not the right image dimensions will be ignored by the randomizer (something you won't need to worry about if you use the editor).

## T&S Portals

T&S Portal images can be of any size, but it is recommended that the images are at least 63px x 63px. All images that are not 63px x 63px in size will be rescaled to that size. Any non-square images will have a square portion of that image selected to ensure no undesirable axis stretching takes place.

All T&S Portal images need to be placed in the `textures/tns_portal/` directory.

## Paintings

Painting images can be of any size, but it is recommended that the images are at least 128px x 128px to work with the bigger paintings (namely those in the museum). All images that do not match the target painting size will be rescaled to that size. Any image that doesn't match the aspect ratio of the target painting will take a portion of your selected image that is the correct aspect ratio to ensure no undesirable axis stretching.

All T&S Portal images need to be placed in the `textures/paintings/` directory.