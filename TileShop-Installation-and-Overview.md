## Installation Requirements
TileShop is a Windows-only WPF application targeting .NET Core 3.1.

[.NET Core 3.1 Desktop Runtime Download](https://dotnet.microsoft.com/download/dotnet-core/3.1)

Download latest TileShop version

[TileShop Releases](https://github.com/stevemonaco/ImageMagitek/releases)

## Build Requirements
TileShop was created using C# and Visual Studio Community with several libraries from the development community that can be obtained via NuGet.

If you wish to build the project from source code, you must also build and include [Monaco.PathTree](https://github.com/stevemonaco/Monaco.PathTree). There is no NuGet package for this at the moment.

## Major Features

### Project-based Workflows
* Add Files to browse/edit like typical graphical editors
* Define Scattered Arrangers to reference File graphics and permanently store your arrangements
* Define Palettes to apply to your Scattered Arrangers and view/edit graphics in real colors
* Saves to a hand-editable XML project file

### Scattered Arrangers
* Supports Tiled and Single element layouts
* Supports Indexed and Direct color types
* Allows references to multiple Palettes and Files per Scattered Arranger
* Can be export and imported to PNG

### Palettes
* Apply to Scattered Arrangers to view graphics in real colors
* Save color edits directly to the game

### Color Remapping
* Quickly remap an image's colors to other colors within the palette

### Supported Graphics
* NES 1bpp, NES 2bpp
* SNES 2bpp, 3bpp, 4bpp, 8bpp, Mode 7
* PSX 4bpp, 8bpp, 16bpp, 24bpp
* Others: NeoGeo Pocket 2bpp, VirtualBoy 2bpp, Game Gear 4bpp, Genesis 4bpp, GBA 4bpp

## Major Planned Features
* Bit-level support for arrangers
* Palette support for additional systems (NES and others)
* Rewrite of User-Defined XML Codecs
* Allow User-Defined .NET Codecs
* Implement Plugin support

## Potential Features
* Per-project layout saving