Welcome to the building wiki!
浏览器里播放插件和独立音乐播放器混音BUG
```
/ # ls -l /system/app
total 40812
-rw-r--r--    1 1013     1013         97697 May 16 06:41 AccountAndSyncSettings.apk
-rw-r--r--    1 1013     1013         15493 May 16 06:41 ApplicationsProvider.apk
-rwxr-xr-x    1 1013     1013        313013 May 16 06:45 AppsWidgetNew.apk
-rw-r--r--    1 1013     1013        417642 May 16 06:44 Browser.apk
-rw-r--r--    1 1013     1013         81192 May 16 06:43 Calculator.apk
-rw-r--r--    1 1013     1013        349346 May 16 06:41 CalendarProvider.apk
-rwxr-xr-x    1 1013     1013         69869 May 16 06:45 CarDvd.apk
-rwxr-xr-x    1 1013     1013       2738547 May 16 06:45 CarInitDevice.apk
-rw-r--r--    1 1013     1013        928447 May 16 06:45 Contacts.apk
-rw-r--r--    1 1013     1013        151747 May 16 06:44 ContactsProvider.apk
-rw-r--r--    1 1013     1013         10067 May 16 06:41 DefaultContainerService.apk
-rw-r--r--    1 1013     1013        309544 May 16 06:42 DeskClock.apk
-rw-r--r--    1 1013     1013         47029 May 16 06:41 DownloadProvider.apk
-rw-r--r--    1 1013     1013         11355 May 16 06:41 DrmProvider.apk
-rw-r--r--    1 1013     1013        800803 May 16 06:41 Email.apk
-rwxr-xr-x    1 1013     1013        460578 May 16 06:45 FileExplorer.apk
-rw-r--r--    1 1013     1013        542070 May 16 06:42 Gallery3D.apk
-rwxr-xr-x    1 1013     1013       1417139 May 16 06:45 GoogleServicesFramework_FroyoOffic.apk
-rw-r--r--    1 1013     1013          7719 May 16 06:41 HTMLViewer.apk
-rw-r--r--    1 1013     1013        589514 May 16 06:44 LatinIME.apk
-rwxr-xr-x    1 1013     1013      15137932 May 16 06:45 Launcher.apk
-rw-r--r--    1 1013     1013       1069993 May 16 06:41 LiveWallpapers.apk
-rw-r--r--    1 1013     1013         34780 May 16 06:41 LiveWallpapersPicker.apk
-rw-r--r--    1 1013     1013        214040 May 16 06:41 MagicSmokeWallpapers.apk
-rw-r--r--    1 1013     1013        741290 May 16 06:44 Mms.apk
-rw-r--r--    1 1013     1013        458321 May 16 06:42 Music.apk
-rwxr-xr-x    1 1013     1013        287443 May 16 06:45 NetworkLocation.apk
-rwxr-xr-x    1 1013     1013        427815 May 16 06:45 NewVideo.apk
-rw-r--r--    1 1013     1013         33688 May 16 06:41 PackageInstaller.apk
-rw-r--r--    1 1013     1013       1157052 May 16 06:45 Phone.apk
-rw-r--r--    1 1013     1013         13297 May 16 06:41 PicoTts.apk
-rw-r--r--    1 1013     1013          3636 May 16 06:41 Provision.apk
-rw-r--r--    1 1013     1013        491906 May 16 06:44 QuickSearchBox.apk
-rwxr-xr-x    1 1013     1013       7160956 May 16 06:45 Settings.apk
-rw-r--r--    1 1013     1013         43206 May 16 06:41 SettingsProvider.apk
-rw-r--r--    1 1013     1013         93295 May 16 06:41 SoundRecorder.apk
-rwxr-xr-x    1 1013     1013        589119 May 16 06:45 SunmiyoAudio.apk
-rwxr-xr-x    1 1013     1013         44774 May 16 06:45 SunmiyoAux.apk
-rwxr-xr-x    1 1013     1013       1392211 May 16 06:45 SunmiyoBluetooth.apk
-rwxr-xr-x    1 1013     1013        240365 May 16 06:45 SunmiyoIpod.apk
-rwxr-xr-x    1 1013     1013        255426 May 16 06:45 SunmiyoSteerWheel.apk
-rw-r--r--    1 1013     1013         59429 May 16 06:44 TelephonyProvider.apk
-rw-r--r--    1 1013     1013         43584 May 16 06:41 Term.apk
-rw-r--r--    1 1013     1013         30823 May 16 06:41 TtsService.apk
-rw-r--r--    1 1013     1013         10148 May 16 06:41 UserDictionaryProvider.apk
-rw-r--r--    1 1013     1013        141801 May 16 06:41 VisualizationWallpapers.apk
-rw-r--r--    1 1013     1013         20702 May 16 06:41 VpnServices.apk
-rwxr-xr-x    1 1013     1013        338189 May 16 06:45 WeatherClock.apk-
-rwxr-xr-x    1 1013     1013       1007832 May 16 06:45 musicplayer.apk
-rwxr-xr-x    1 1013     1013        627928 May 16 06:45 newsunmiyoRadio.apk


/*************************网页里插件播放音乐*************************/
keymask[1] = KEY_PRESS 
W/KeyCharacterMap(  702): No keyboard for id 0
W/KeyCharacterMap(  702): Using default keymap: /system/usr/keychars/qwerty.kcm.bin
D/skia    (  702): purging 190K from font cache [21 entries]
D/dalvikvm(  408): GC_EXPLICIT freed 3368 objects / 263312 bytes in 37ms
D/SntpClient(   98): request time failed: java.net.SocketException: Address family not supported by protocol
D/dalvikvm(  282): GC_EXPLICIT freed 4428 objects / 192960 bytes in 46ms
I/ActivityManager(   98): Starting activity: Intent { act=android.intent.action.VIEW cat=[android.intent.category.BROWSABLE] dat=http://m.youku.com/smartphone/channels?cid=95 cmp=com.android.browser/.BrowserActivity }
D/skia    (  702): purging 194K from font cache [23 entries]
D/dalvikvm(  399): GC_EXPLICIT freed 8142 objects / 432984 bytes in 45ms
I/ActivityManager(   98): Starting activity: Intent { act=android.intent.action.VIEW cat=[android.intent.category.BROWSABLE] dat=http://m.youku.com/smartphone/process?copid=top9hotvideo0008&table=hot&version=2 cmp=com.android.browser/.BrowserActivity }
I/ActivityManager(   98): Starting activity: Intent { act=android.intent.action.VIEW cat=[android.intent.category.BROWSABLE] dat=http://m.youku.com/smartphone/detail?vid=XNTU4MDc3Nzk2 cmp=com.android.browser/.BrowserActivity }
D/dalvikvm(  702): GC_FOR_MALLOC freed 4553 objects / 421104 bytes in 54ms
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeSurfaceCreated (I)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeSurfaceChanged (IIII)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeSurfaceDestroyed (I)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeIsARGBSurface (I)Z was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeIsOpenGLEnabled (I)Z was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeSetEGL (ILcom/adobe/flashplayer/FlashEGL;)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeTouchEvent (IIFFFF)Z was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeMenuItemSelectEvent (II)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeOrientationChanged (IIII)V was already registered/resolved?
W/dalvikvm(  702): Warning: Lcom/adobe/flashplayer/FlashPaintSurface;.nativeTimerCallback (II)V was already registered/resolved?
E/browser (  702): Console: Uncaught TypeError: Cannot read property 'currentTime' of undefined http://m.youku.com/smartphone_static/youku.js:1
D/dalvikvm(  702): GC_FOR_MALLOC freed 5044 objects / 488920 bytes in 43ms
E/browser (  702): Console: Uncaught TypeError: Cannot read property 'currentTime' of undefined http://m.youku.com/smartphone_static/youku.js:1
D/dalvikvm(   98): GC_FOR_MALLOC freed 15936 objects / 827000 bytes in 71ms
E/browser (  702): Console: Uncaught TypeError: Cannot read property 'currentTime' of undefined http://m.youku.com/smartphone_static/youku.js:1
E/browser (  702): Console: Uncaught TypeError: Cannot read property 'currentTime' of undefined http://m.youku.com/smartphone_static/youku.js:1
E/browser (  702): Console: Uncaught TypeError: Cannot read property 'currentTime' of undefined http://m.youku.com/smartphone_static/youku.js:1
D/skia    (  702): purging 297K from font cache [22 entries]
D/dalvikvm(  702): GC_FOR_MALLOC freed 6435 objects / 594704 bytes in 43ms
E/AudioFlinger(   57): ---android_media_MediaPlayer_setAudioStreamType prop_navi name is cld.navi.c2556.mainframe 
E/AudioFlinger(   57): android_media_MediaPlayer_setAudioStreamType: vvv pid 702 (com.android.browser)
D/ALSAModule(   57): open called for devices 00000002 in mode 0.already poweron
..
E/ALSALib (   57): external/alsa-lib/src/pcm/pcm.c:2210:(snd_pcm_open_noupdate) Unknown PCM AndroidPlayback_Speaker_normal
------------reg[0x3c] = 0xe730
E/ALSALib (   57): external/alsa-lib/src/pcm/pcm.c:2210:(snd_pcm------------reg[0x3e] = 0x9600
_open_noupdate) Unknown PCM AndroidPlayback_Speaker
E/ALSALib (------------reg[0x3a] = 0x8030
   57): external/alsa-lib/src/pcm/pcm.c:2210:(snd_pcm_open_noupd------------reg[0x3c] = 0x1000
ate) Unknown PCM AndroidPlayback
------------reg[0x3a] = 0x8800
------------reg[0x3c] = 0x20c3
------------reg[0x3e] = 0x8003
------------reg[0x36] = 0x166d
------------reg[0x44] = 0x2323
I/ALSAModule(   57): Initialized ALSA PLAYBACK device default
I/global  (  408): Default buffer size used in BufferedInputStream constructor. It would be better to be explicit if an 8k buffer is required.
D/dalvikvm(  702): GC_FOR_MALLOC freed 11492 objects / 534448 bytes in 49ms
D/dalvikvm(  702): GC_FOR_MALLOC freed 11500 objects / 562784 bytes in 49ms



/****************************************************************************************************************/
W/webview (  456): Miss a drag as we are waiting for WebCore's response for touch down.
W/webview (  456): Miss a drag as we are waiting for WebCore's response for touch down.
W/webview (  456): Miss a drag as we are waiting for WebCore's response for touch down.
E/AudioFlinger(   55): ---android_media_MediaPlayer_setAudioStreamType prop_navi name is cld.navi.c2556.mainframe 
E/AudioFlinger(   55): android_media_MediaPlayer_setAudioStreamType: vvv pid 456 (com.android.browser)
already poweron
------------reg[0x3c] = 0xe730
------------reg[0x3e] = 0x9600
------------reg[0x3a] = 0x8030
D/ALSAModule(   55): open called for devices 00000002 in mode 0.------------reg[0x3c] = 0x1000
..
E/ALSALib (   55): external/alsa-lib/src/pcm/pcm.c:2210:(snd------------reg[0x3a] = 0x8800
_pcm_open_noupdate) Unknown PCM AndroidPlayback_Speaker_normal
------------reg[0x3c] = 0x20c3
E/ALSALib (   55): external/alsa-lib/src/pcm/pcm.c:2210:(snd_pcm------------reg[0x3e] = 0x8003
_open_noupdate) Unknown PCM AndroidPlayback_Speaker
E/ALSALib (   55): external/alsa-lib/src/pcm/pcm.c:2210:(snd_pcm_open_noupd------------reg[0x36] = 0x166d
ate) Unknown PCM AndroidPlayback
------------reg[0x44] = 0x2323
I/ALSAModule(   55): Initialized ALSA PLAYBACK device default
I/global  (  330): Default buffer size used in BufferedInputStream constructor. It would be better to be explicit if an 8k buffer is required.
W/webview (  456): Miss a drag as we are waiting for WebCore's response for touch down.
D/skia    (  456): purging 192K from font cache [22 entries]
D/dalvikvm(  456): GC_FOR_MALLOC freed 13692 objects / 542680 bytes in 48ms
D/dalvikvm(  245): GC_FOR_MALLOC freed 1780 objects / 484144 bytes in 50ms
D/dalvikvm(  245): GC_EXPLICIT freed 1087 objects / 98136 bytes in 34ms
I/global  (  330): Default buffer size used in BufferedInputStream constructor. It would be better to be explicit if an 8k buffer is required.
D/dalvikvm(  456): GC_FOR_MALLOC freed 18561 objects / 527336 bytes in 61ms
D/dalvikvm(  181): GC_EXPLICIT freed 415 objects / 15624 bytes in 62ms
D/dalvikvm(  330): GC_EXPLICIT freed 2315 objects / 182088 bytes in 38ms


===========================================================================================================================================
/system/bin # logcat 
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
E/McuWriteReceiver(  219): onReceive
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
E/McuWriteReceiver(  219): onReceive
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
E/McuWriteReceiver(  219): onReceive
D/dalvikvm(   94): GC_FOR_MALLOC freed 19360 objects / 928480 bytes in 108ms
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
E/McuWriteReceiver(  219): onReceive
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
V/MediaPlayerService(   55): [25] isPlaying: 1
E/McuWriteReceiver(  219): onReceive
V/MediaPlayerService(   55): [25] isPlaying: 1
W/KeyCharacterMap( 1207): No keyboard for id 0keymask[1] = KEY_PRESS 


W/KeyCharacterMap( 1207): Using default keymap: /system/usr/keychars/qwerty.kcm.bin



vi frameworks/base/include/ui/KeycodeLabels.h
------------------------------------------------
struct KeycodeLabel {
    const char *literal;
    int value;
};

static const KeycodeLabel KEYCODES[] = {
    { "SOFT_LEFT", 1 },
    { "SOFT_RIGHT", 2 },
    { "HOME", 3 },
    { "BACK", 4 },
    { "CALL", 5 },
    { "ENDCALL", 6 },

    { "MENU", 82 },


vi frameworks/base/core/java/android/view/KeyEvent.java
--------------------------------------------------------
public class KeyEvent implements Parcelable {
    // key codes
    public static final int KEYCODE_UNKNOWN         = 0;
    public static final int KEYCODE_SOFT_LEFT       = 1;
    public static final int KEYCODE_SOFT_RIGHT      = 2;
    public static final int KEYCODE_HOME            = 3;
    public static final int KEYCODE_BACK            = 4;
    public static final int KEYCODE_CALL            = 5;
    public static final int KEYCODE_ENDCALL         = 6;
    public static final int KEYCODE_0               = 7;

    public static final int KEYCODE_CAMERA          = 27;


vi frameworks/base/core/java/android/view/KeyEvent.java
----------------------------------------------------------



/ # cat /system/usr/keylayout/qwerty.kl 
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
key 28    DPAD_CENTER       WAKE_DROPPED
key 108   DPAD_DOWN         WAKE_DROPPED
key 103   DPAD_UP           WAKE_DROPPED
key 102   HOME              WAKE
key 105   DPAD_LEFT         WAKE_DROPPED
key 106   DPAD_RIGHT        WAKE_DROPPED
key 115   VOLUME_UP
key 114   VOLUME_DOWN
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


wei@arcoandroid:~/android/emev_bsp/mydroid$ find -name qwerty.kl |xargs ls -l
-rwxr-xr-x 1 wei wei 1683 2013-05-17 10:36 ./android-fs/system/usr/keylayout/qwerty.kl
-rwxr-xr-x 1 wei wei 1683 2013-05-17 10:36 ./out/target/product/emev/system/usr/keylayout/qwerty.kl
-rwxr-xr-x 1 wei wei 1699 2013-05-17 10:37 ./sdk/emulator/keymaps/qwerty.kl


wei@arcoandroid:~/android/emev_bsp/mydroid/device/renesas/emev$ grep qwerty.kl ./ -r
./AndroidBoard.mk:	$(LOCAL_PATH)/emev-keypad.kl:system/usr/keylayout/qwerty.kl
```

