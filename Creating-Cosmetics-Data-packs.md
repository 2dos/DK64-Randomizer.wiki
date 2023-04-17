## Pack Formats

While usage of cosmetic packs are still underway, we currently support music rando. 
If you want to create your own cosmetic pack you need to adhere to the following format.

Within a zip file, eg: Pack.zip
```
bgm/
    - file.bin
fanfares/
    - file.bin
events/
    - file.bin
```

You can name the files whatever you want they just need to have been converted with the n64 midi tool and saved as a .bin file.
Currently we just randomly select from the whole list of files and will eventually allow specific song placement.

   

## Creating Custom music

### Video Tutorial
[![Video Tutorial - Creating Custom Music](https://img.youtube.com/vi/gvPjUqf4ju4/0.jpg)](https://www.youtube.com/watch?v=gvPjUqf4ju4)

### Additional notes specific to DK64 Randomizer
- From 2.0 onwards, DK64 Randomizer can support files as big as 32768 bytes instead of 16512. Additionally, compressed file sizes aren't a concern with regard to DK64 Randomizer.
