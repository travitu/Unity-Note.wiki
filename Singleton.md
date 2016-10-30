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

シングルトンでxxManager的なクラスを作る

```c#
using UnityEngine;

public class SampleManager : SingletonMonoBehaviour<SampleManager> {

	void Awake () {
		
		if (this != GetInstance) {

			Destroy (this);  // Destroyを利用する側で実装する。
			return;
		}

		DontDestroyOnLoad (this.gameObject); // DontDestroyOnLoadは利用するクラスに応じて使う。
	}

	void Start () {}
	
	void Update () {}
}
```

### インスタンスの生成方法

`SampleManager manager = SampleManager.GetInstance;`
