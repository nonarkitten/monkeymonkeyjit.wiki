There are two basic methods of accessing memory; flat and paged.

## Flat Memory Model

## Paged Memory Model

With paged memory, the entire 16MB memory space is split into 256 regions that are 64KB each. All memory operations will need to indirectly look up the page address which will impact performance a little. However, the paged model is required on systems with memory mirroring and makes code checking faster (in most cases).
