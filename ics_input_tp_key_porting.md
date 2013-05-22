TP_KEY内核部分命令行简单测试
--------------------------------------------------------
```
$ adb shell getevent
add device 1: /dev/input/event1
  name:     "gpio_keypad"
add device 2: /dev/input/event0
  name:     "ft5x0x_ts"

/dev/input/event1: 0001 0066 00000001
/dev/input/event1: 0001 0066 00000000
/dev/input/event1: 0000 0000 00000000
```

framework按键键值命令行简单测试
-------------------------------------------------------
```
HOME键测试
$ adb shell input keyevent 3

BACK键测试
$ adb shell input keyevent 4

MENU键测试
$ adb shell input keyevent 82
```

framework按键键值定义
--------------------------------------------------------
```
vi  frameworks/base/core/java/android/view/KeyEvent.java
public class KeyEvent extends InputEvent implements Parcelable {

   /** Key code constant: Home key.
     * This key is handled by the framework and is never delivered to applications. */
    public static final int KEYCODE_HOME            = 3;

    /** Key code constant: Back key. */
    public static final int KEYCODE_BACK            = 4;

    /** Key code constant: Menu key. */
    public static final int KEYCODE_MENU            = 82;

}
```

TP_KEY配置文件定位查找
----------------------------------------------------
```
$ adb shell logcat -s EventHub
--------- beginning of /dev/log/main
--------- beginning of /dev/log/system
I/EventHub(  145): New device: id=1, fd=101, path='/dev/input/event1', name='gpio_keypad', classes=0x1, configuration='/system/usr/idc/gpio_keypad.idc', keyLayout='/system/usr/keylayout/qwerty.kl', keyCharacterMap='/system/usr/keychars/qwerty.kcm', builtinKeyboard=true
I/EventHub(  145): New device: id=2, fd=117, path='/dev/input/event0', name='ft5x0x_ts', classes=0x14, configuration='/system/usr/idc/ft5x0x_ts.idc', keyLayout='', keyCharacterMap='', builtinKeyboard=false
```

配置文件内容
```
$ adb shell cat /system/usr/idc/gpio_keypad.idc
touch.deviceType = touchScreen
touch.orientationAware = 1

keyboard.layout = qwerty
keyboard.characterMap = qwerty
keyboard.orientationAware = 1
keyboard.builtIn = 1

cursor.mode = navigation
cursor.orientationAware = 1


$ adb shell cat /system/usr/keylayout/qwerty.kl
key 399   GRAVE
key 2     1
key 3     2
key 4     3
key 5     4
key 6     5
key 7     6
key 8     7
key 9     8
key 10    9
key 11    0
key 158   BACK              WAKE_DROPPED
key 230   SOFT_RIGHT        WAKE
key 60    SOFT_RIGHT        WAKE
key 107   ENDCALL           WAKE_DROPPED
key 62    ENDCALL           WAKE_DROPPED
key 229   MENU              WAKE_DROPPED
key 139   MENU              WAKE_DROPPED
key 59    MENU              WAKE_DROPPED
key 127   SEARCH            WAKE_DROPPED
key 217   SEARCH            WAKE_DROPPED
key 228   POUND
key 227   STAR
key 231   CALL              WAKE_DROPPED
key 61    CALL              WAKE_DROPPED
key 232   DPAD_CENTER       WAKE_DROPPED
key 108   DPAD_DOWN         WAKE_DROPPED
key 103   DPAD_UP           WAKE_DROPPED
key 102   HOME              WAKE
key 105   DPAD_LEFT         WAKE_DROPPED
key 106   DPAD_RIGHT        WAKE_DROPPED
key 115   VOLUME_UP         WAKE
key 114   VOLUME_DOWN       WAKE
key 116   POWER             WAKE
key 212   CAMERA

key 16    Q
key 17    W
key 18    E
key 19    R
key 20    T
key 21    Y
key 22    U
key 23    I
key 24    O
key 25    P
key 26    LEFT_BRACKET
key 27    RIGHT_BRACKET
key 43    BACKSLASH

key 30    A
key 31    S
key 32    D
key 33    F
key 34    G
key 35    H
key 36    J
key 37    K
key 38    L
key 39    SEMICOLON
key 40    APOSTROPHE
key 14    DEL
        
key 44    Z
key 45    X
key 46    C
key 47    V
key 48    B
key 49    N
key 50    M
key 51    COMMA
key 52    PERIOD
key 53    SLASH
key 28    ENTER
        
key 56    ALT_LEFT
key 100   ALT_RIGHT
key 42    SHIFT_LEFT
key 54    SHIFT_RIGHT
key 15    TAB
key 57    SPACE
key 150   EXPLORER
key 155   ENVELOPE        

key 12    MINUS
key 13    EQUALS
key 215   AT

# On an AT keyboard: ESC, F10
key 1     BACK              WAKE_DROPPED
key 68    MENU              WAKE_DROPPED


$ adb shell cat /system/usr/keychars/qwerty.kcm
type ALPHA

key A {
    label:                              'A'
    number:                             '2'
    base:                               'a'
    shift, capslock:                    'A'
    alt:                                '#'
    shift+alt, capslock+alt:            none
}

key B {
    label:                              'B'
    number:                             '2'
    base:                               'b'
    shift, capslock:                    'B'
    alt:                                '<'
    shift+alt, capslock+alt:            none
}
```


TP_KEY配置文件定位查找代码实现
-------------------------------------------------
```
/frameworks$ cgrep loadConfiguration
./base/services/input/EventHub.cpp:936:    loadConfigurationLocked(device);
./base/services/input/EventHub.cpp:1096:void EventHub::loadConfigurationLocked(Device* device) {
./base/services/input/EventHub.h:325:    void loadConfigurationLocked(Device* device);
```


KEY内核驱动实现
---------------------------------------------------
初始化配置
```
   input_dev->evbit[0] = BIT(EV_KEY);
   input_dev->name = GPIO_KEYPAD_NAME;
   input_dev->phys = GPIO_KEYPAD_NAME;
   input_dev->id.version = 0x01;

   set_bit(KEY_HOME, input_dev->keybit);
   set_bit(KEY_BACK, input_dev->keybit);
   set_bit(KEY_MENU, input_dev->keybit);
```
上报按键扫描码
```
  input_report_key(input_dev, hw_info[HOME].keycode, 1);
  input_report_key(input_dev, hw_info[HOME].keycode, 0);
  input_sync(input_dev);
```