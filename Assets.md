Status: proposal

A method is needed for defining groups of assets which are used by a scene.  This will simplify management and distribution of assets, and provide an easy way to import content from the web or from other marketplaces.

# Asset

An `Asset` defines a specific resource.  The following types of Assets should be supported:  

### AssetModel
 * src: URL to load model from
 * type: Collada, FBX, OBJ, JSON, STL, etc.

### AssetGeometry
 * src: URL to load geometry from

### AssetTexture
 * src: URL to load texture from

### AssetScript
 * src: URL to load script from

### AssetThing
 * src: URL to load thing definition from

### AssetShader
 * vertex: URL to load vertex shader from
 * fragment: URL to load fragment shader from

### AssetSound
 * src: URL to load sound from
 * loop

# AssetPack
A collection of any number of related `Asset` objects.  
