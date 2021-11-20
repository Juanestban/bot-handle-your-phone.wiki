### this will page for can handle command from adb devices (mobile)

- insert text:
```bash
adb shell input text "insert%syour%stext%shere"
```
> Result: (obs: %s means SPACE)

- Event codes:
```bash
adb shell input keyevent 82
```
> Result: (82 ---> MENU_BUTTON)

- Tap X, Y position:
```bash
adb shell input tap 500 1450
```
> Result: To find the exact X,Y position you want to Tap go

- Swipe X1 Y1 X2 Y2 [ duration(ms) ]:
```bash
adb shell input swipe 100 500 100 1450 100
```
> Result: in this example X1=100, Y1=500, X2=100, Y2=1450, Duration = 100ms

- LongPress X Y:
```bash
adb shell input swipe 100 500 100 500 250
```
> Result: we utilise the same command for a swipe to emulate a long press
> In this example X=100, Y=500, Duration = 250ms
