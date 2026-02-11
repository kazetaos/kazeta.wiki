# Cart media

SD cards are the preferred media because they look and feel like game cartridges, are mostly uniform in design, and have a flat surface to which labels can be applied.

Unfortunately, SD cards are not very fast. But for most games a speed class of C10/U1 is sufficient. Anything lower and reading as well as writing carts becomes very slow.

# Create cart
1. Format your media with the ext4 (casefold off) Linux file system. Ensure the name/label of the media does not contain any spaces or other special characters.
2. Copy the game files to the storage media, storing the game files in a standard location such as a folder named "content" is recommended for easy organization. However, some Windows games will only work when their executable is placed at the top level of the storage media. If the game must be installed, use Wine, Proton, Heroic Launcher, or others to install the game, then copy the game files to the storage media. A tool to easily install games directly to storage media is currently in development.
3. The icon must be in PNG format. For best results, use a 32x32 icon. Some sources for icons are https://steamgriddb.com or https://steamdb.info
4. Copy your desired runtime file to the top level of the storage media
5. Using [this reference document](https://github.com/kazetaos/kazeta/wiki/Kazeta-Info-(KZI)-File-Reference) create a Kazeta info (``.kzi``) file at the top level of the storage media


# Labels

Labels for SD cards are roughly 2 x 2.5 cm. You can purchase sticker labels around that size online and print, or hand write game titles and affix the labels to your SD cards.

For a premium look and feel, find a local or online print service that can print stickers for you. However, it may be difficult to find a service that is economical.