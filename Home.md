12 byte Header
52 byte unknown. Havn't look into those
int bsrType; rages from 0x20000 to 0x20006 (could be more)
string bsrTitle;
From here on out they seem to differ depending on their bsrType
28 byte unknown
string meshReference Not in every .bsr. References a .bms file. Although the .bms file referenfces come later.
float[2,6] boundingBox; outlines the mesh
int unknown;

int bmtFileCount;
int unknown;
string[btmFileCount] paths to the different materials used on the model

int bmsFileCount;
string[bmsFileCount] paths to the different meshes used 

int unknown
int unknown

int banFileCount;
string[banFileCount] paths to the different animation files 

int bskFileCount; should be 1 for most models
string[bskFileCount] path to the skeleton files.

this is how far im parsing these files right now