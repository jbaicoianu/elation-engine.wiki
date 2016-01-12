Status: proposal

A method is needed for defining groups of assets which are used by a scene.  This will simplify management and distribution of assets, and provide an easy way to import content from the web or from other marketplaces.

# Asset

An `Asset` defines a specific resource.  The following types of Assets should be supported:  

### AssetTexture
 * src: URL to load texture from

### AssetModel
 * src: URL to load model from
 * type: Collada, FBX, OBJ, JSON, STL, etc.

### AssetSound
 * src: URL to load sound from
 * loop

# AssetPack

