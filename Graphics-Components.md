# Components

## Overview
The graphics systems relies on components, component builders, and component connectors. Components generally just hold variable data. Component builders will create a map of a given component type based on content of a configuration file. The configuration file must be formed specifically for the component being built). Component connectors *glue* together simple components that were previously generated. Connectors will do the *gluing* using a configuration file and one or more component maps. The configuration file will provide the Id of various components being connected. A copy of the component is the retrieved from the corresponding component map.

**Every component (simple to functional) must have an** ```<Id>``` **tag that is unique to that configuration file**. For example, a configuration file for all ```Texture_imageCMP``` (CMP-->Component) will look like the following:
```xml
<TextureImage>
   <Id>1</Id>
   <Path>/path/to/image1.jpg</Path> <!-- if Linux -->
</TextureImage>
<TextureImage>
   <Id>2</Id>
   <Path>C:\\path\\to\\another-image.png</Path> <!-- if windows -->
</TextureImage>
```

## Construction Flow
The basic structure of the system is all relevant data like vertex points, shader file paths, etc. are defined in configuration files. The simplest of the configuration files represent components. Class objects with the suffix **CMP** represent low-level components that generally just hold data.

System initialization begins by constructing all simple-level components. Class objects with the suffix **BLDR** are *component builders*. The XML snippet above defines two ```Texture_imageCMP``` components. These components provide a reference to an image file. ```Texture_imageBLDR``` (sort of a ```Texture_imageCMP``` factory) will use a configuration file to generate a map of ``` Texture_imageCMP``` objects where Id is the key. For example:
```cpp
#include "Texture_imageBLDR.h"

void some_function()
{
    Texture_imageBLDR Img_bldr;
    Img_bldr.set_config("C:\\base\\directory\\config\\image-filepaths.xml");
    std::map<unsigned int, Texture_imageCMP> Image_map = Img_bldr.build_map();
    const char* File_path = Image_map[2].get_filepath(); // File_path would equal C:\\path\\to\\another-image.png
                                                         // assuming we are using the example config file above
}

```
A single configuration may define one or more components; however, all components in that configuration are the exact same type of component. Meaning, one configuration file can provide the file path of 100 image files, but it cannot provide 100 image file paths and 50 shader file paths. The image and shader file paths are defined in separate configuration files. At the lowest-level are simple components.

Simple components provide some value such as a file path and nothing more. Composite components are generally just a collection of simple components. A composite component may provide information like a file path or window hint, but what differntiates a composite component from a simple component is composite components also specify the id of one or more simple components.
