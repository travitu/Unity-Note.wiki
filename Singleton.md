## ジェネリックを使ったシングルトン

```c#
using UnityEngine;
using System.Collections;

public class SingletonMonoBehaviour<T> : MonoBehaviour where T : MonoBehaviour {

	private static T instance;

	public static T GetInstance {

		get {

			if (instance == null) {
				
				instance = (T)FindObjectOfType (typeof(T));

				if (instance == null) {
					Debug.LogError (typeof(T) + "is nothing");
				}
			}

			return instance;
		}
	}
}
```

### 使用例

```c#
using UnityEngine;

public class SampleManager : SingletonMonoBehaviour<SampleManager> {

	void Awake () {
		
		if (this != GetInstance) {

			Destroy (this);
			return;
		}

		DontDestroyOnLoad (this.gameObject);
	}

	void Start () {}
	
	void Update () {}
}
```
