# uGUI Tips

### Imageのalphaを変更する
Hierarchy
```
Main Camera
Canvas
- TestImage
```

```C#
using UnityEngine;
using System.Collections;
using UnityEngine.UI;
...
public TestImage testImage;
...

Image image = testImage.GetComponent<Image> ();
Color currentColor = image.color;
currentColor.a = 0;
image.color = currentColor;
```