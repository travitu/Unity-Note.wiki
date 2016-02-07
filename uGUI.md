# uGUI Tips

### Imageのalphaを変更する
**Hierarchy**
```
Main Camera
Canvas
- TestImage
```
**Script**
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

***
### Canvas内のComponentの子のComponentを取得し、表示or非表示を行う
**Hierarchy**
```
Main Camera
Canvas
- ChildA(Image)
- - ChildB(Image)
```
**Script**
```C#
using UnityEngine;
using System.Collections;
using UnityEngine.UI;

public class Thumbnail : MonoBehaviour {

	public Canvas canvas;

	// Use this for initialization
	void Start () {
	}
	
	// Update is called once per frame
	void Update () {
	}

	public void hideChildB () {

		// ChildBの表示/非表示を切り替える
		foreach (Transform child in canvas.transform){
			if(child.name == "ChildA"){
				foreach (Transform child2 in child.transform){
					if (child2.name == "ChildB") {
						Image image = child2.gameObject.GetComponent<Image>();
						if (image.isActiveAndEnabled) {
							image.enabled = false;
							image.gameObject.SetActive (false);
						} else {
							image.enabled = true;
							image.gameObject.SetActive (true);
						}
						break;
					}
				}
			}
		}
	}
}
```