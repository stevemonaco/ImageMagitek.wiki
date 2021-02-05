TileShopCLI is a cross-platform command line interface utility that can import and export resources from TileShop projects. Commands and option flags are case-insensitive.

Currently, only arrangers can be imported and exported. The image format is PNG.

# Portable vs x64

Documentation shown here is for the x64 Windows exe. If you are using the portable release, replace `TileShopCLI` with `dotnet TileShopCLI.dll`. You must have the .NET runtime available through your terminal to do this.

# Commands

## Export

Exports one or more project resources by resource key to the specified ExportDirectory. `-f` will force an overwrite of existing files.

`TileShopCLI Export [-f] project.xml ExportDirectory ResourceKey1 ResourceKey2 ResourceKey3 ...`

## ExportAll

Exports all project resources to the specified ExportDirectory. `-f` will force an overwrite of existing files.

`TileShopCLI ExportAll [-f] project.xml ExportDirectory`

## Import

Imports one or more project resources by relative resource location. This location must match the project resource key. Missing resources are skipped.

`TileShopCLI Import project.xml ImportDirectory ResourceLocation1 ResourceLocation2 ResourceLocation3`

## ImportAll

Imports all project resources. Missing resources are skipped.

`TileShopCLI ImportAll project.xml ImportDirectory`

## Print

Prints all project resource keys contained by the given project.

`TileShopCLI Print`

# Resource Keys

Resource keys are fairly flexible in regard to leading and trailing slashes as well as backslash vs forward slash. The preferred syntax is `/Project/Folder/Folder/Resource`, but many can be used as shown in the examples.

# Caveats

Projects can contain the same arranger element many times. When importing from images edited by a third-party graphics program which have no concept of repeated elements, TileShop will always overwrite elements referencing the same file region. This will be an issue if the pixel data for an element varies across references. The file region's final data will come from the last resource key inserted containing the element and if multiple references come from within that same arranger, the insertion order is currently iterated left-to-right then top-to-bottom.

# Examples

`TileShopCLI Print ff2.xml`

`TileShopCLI Export ff2.xml FF2Extract "/FF2/Character Overworld Sprites/Cecil Map" "FF2\Portraits"`

`TileShopCLI ExportAll -f ff2.xml FF2Extract`

`TileShopCLI Import ff2.xml FF2Extract "FF2\Character Overworld Sprites\Cecil Map" "/FF2/Portraits"`

`TileShopCLI ImportAll ff2.xml FF2Extract`