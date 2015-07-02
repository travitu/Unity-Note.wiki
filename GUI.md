## Button

```
void action1() {
    Debug.Log ("tap");
}

void OnGUI() {
    if (GUI.Button (new Rect (30, 30, 120, 30), " Button1")) {
        action1(); 
    }
}
```