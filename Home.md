<h1 align="center">THE X-PLANE PLUGIN SDK</h1>

This repository mirrors the current X-Plane SDK found on the X-Plane developer website. This repository contains the files necessary to build plugins for X-Plane.
The X-Plane plugin website can be found [here](https://developer.x-plane.com/sdk/) if you wish to download it directly from their website.

This repository contains a more thoroughly documented SDK including tech notes, sample
plugins, sample code, contact information, and links to the latest versions of
this SDK.

<h2>SDK FILES</h2>

| | Directory     | Description |
|---| --------------| ----------- |
|:page_facing_up:| license.txt	| Copyright information for this download. |
|:file_folder:| CHeaders	| Header files for compiling C/C++ plugins |
|:file_folder:| Delphi	| Interfaces for compiling Pascal plugins |
|:file_folder:| Libraries	| Import libraries for linking on Windows and frameworks for linking on Mac. |

> [!NOTE]
> There are no import/link-time libraries for Linux; on Linux, plugins simply leave SDK symbols undefined and they are discovered at runtime. The SDK website explains this process in more detail.
