# LC — 5-appLifecycle (1)

Source: [5-appLifecycle (1).pdf](../../lecs/5-appLifecycle%20%281%29.pdf)

Page headings below use physical PDF page numbers, starting at 1. Extracted text preserves slide wording; PDF images, diagrams and spatial code layout remain authoritative.

## PDF page 1

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=1)

```text
CSE431
Mobile Programming

          Fall 2026
```

## PDF page 2

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=2)

```text
CSE431


Mobile Programming
Fall 2026




                     Dr. Niveen Nasr El-Den
```

## PDF page 3

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=3)

```text
The app lifecycle
What the operating system does to your app when the user leaves it, with real device logs




CSE431 Mobile Programming · Module 4                                                        3
```

## PDF page 4

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=4)

```text
LIFECYCLE · 1


Five states, one enum: AppLifecycleState
Module 3 introduced them; today we watch them fire on a real device




                                  →                               →                                →                            →


         resumed                           inactive                         hidden                          paused                    detached
   Visible, receiving input            Transitioning; input not       Not visible, still running       In the background, not       No view; about to be
                                               delivered                                                      executing                  torn down




           Typical path when leaving: resumed → inactive → hidden → paused. Coming back reverses it. detached only when the app is really
           closing.




CSE431 Mobile Programming · Module 4                                                                                                                       4
```

## PDF page 5

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=5)

```text
LIFECYCLE · 2


Listening to lifecycle changes
AppLifecycleListener (Flutter 3.13+) gives one callback per transition; the logs on the next slides come from it

  MODERN: APPLIFECYCLELISTENER                                                     CLASSIC: OBSERVER

  class _HomeState extends State<Home> {                                           class _HomeState extends State<Home>
    late final AppLifecycleListener _listener;                                         with WidgetsBindingObserver {
    @override                                                                        @override
    void initState() {                                                               void initState() {
      super.initState();                                                               super.initState();
      _listener = AppLifecycleListener(                                                WidgetsBinding.instance.addObserver(this);
         onInactive: () => debugPrint('== inactive'),                                }
         onHide:     () => debugPrint('== hide'),
         onPause:    () => debugPrint('== pause'),    // save here                     @override
         onRestart: () => debugPrint('== restart'),                                    void didChangeAppLifecycleState(
         onShow:     () => debugPrint('== show'),                                          AppLifecycleState state) {
         onResume:   () => debugPrint('== resume'),                                      debugPrint('state: $state');
         onDetach:   () => debugPrint('== detach'),                                    }
      );
    }                                                                                  @override
    @override                                                                          void dispose() {
    void dispose() {                                                                     WidgetsBinding.instance
      _listener.dispose();                                                                   .removeObserver(this);
      super.dispose();                                                                   super.dispose();
    }                                                                                  }
  }                                                                                }


CSE431 Mobile Programming · Module 4                                                                                                5
```

## PDF page 6

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=6)

```text
LIFECYCLE · 3


Scenario 1: pressing the Home button
App started, then the user presses Home

  ADB LOGCAT (REAL, UNEDITED)                                                                         Action sequence
  15:45:51.891 flutter com.example.applifecycle I == inactive
                                                                                                       1   App started
  15:45:54.255 flutter com.example.applifecycle I == hide
  15:45:54.298 flutter com.example.applifecycle I == pause
                                                                                                       2   Home button pressed

                                                                                                       3   Home screen is showing



                Reading the evidence
                inactive fires the moment the transition begins: still visible, no longer receiving
                input. hide confirms the app is off screen. pause means Flutter has stopped
                running your Dart code: timers, animations and streams are frozen from here.




CSE431 Mobile Programming · Module 4                                                                                                6
```

## PDF page 7

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=7)

```text
LIFECYCLE · 4


Scenario 2: bringing the app back
Continuing from scenario 1: the user reopens the app

  ADB LOGCAT (REAL, UNEDITED)                                                                        Action sequence
  15:47:06.539 flutter com.example.applifecycle I == restart
                                                                                                      1   App in the background
  15:47:06.556 flutter com.example.applifecycle I == show
  15:47:07.168 flutter com.example.applifecycle I == resume
                                                                                                      2   User taps the app icon

                                                                                                      3   App is in front again



                Reading the evidence
                The mirror image of scenario 1. restart fires as the app leaves paused, show as it
                becomes visible, and resume when it receives input again:
                AppLifecycleState.resumed, about 600 ms after the transition starts.




CSE431 Mobile Programming · Module 4                                                                                               7
```

## PDF page 8

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=8)

```text
LIFECYCLE · 5


Scenario 3: pressing Back until the app closes
A fresh start, then Back: a different ending from scenario 1

  ADB LOGCAT (REAL, UNEDITED)                                                                   Action sequence
  15:50:04.696 flutter com.example.applifecycle I == inactive
                                                                                                 1   App started
  15:50:05.787 flutter com.example.applifecycle I == hide
  15:50:05.788 flutter com.example.applifecycle I == pause
                                                                                                 2   Back button pressed
  15:50:05.800 flutter com.example.applifecycle I == detach
                                                                                                 3   App closes



                Reading the evidence
                One extra line: detach. Home only backgrounds the app (it can resume), while
                Back out of the last screen tears the Flutter view down. pause and detach are
                only 12 ms apart.




CSE431 Mobile Programming · Module 4                                                                                       8
```

## PDF page 9

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=9)

```text
LIFECYCLE · 6


Three scenarios, side by side
The same states, reaching different endings depending on how the user leaves


 Scenario                                 Observed, in order                          Reaches detach?


 1 · Home pressed                         inactive → hide → pause                     No: app stays alive in the background


 2 · App reopened                         restart → show → resume                     N/A: back to resumed


 3 · Back, app closed                     inactive → hide → pause → detach            Yes: Flutter view torn down



                Save at pause                                                  Never rely on detach
                Users switch apps far more often than they close them, and     It does not fire on Home, and is not guaranteed even on a
                the system may kill a paused app without warning.              full close.




CSE431 Mobile Programming · Module 4                                                                                                       9
```

## PDF page 10

Visual transcription (original PDF image inspected): Flutter App Lifecycle vs. Widget Lifecycle. App lifecycle describes the entire application: resumed, inactive, hidden, paused, detached. Widget lifecycle describes a specific widget/screen. StatelessWidget: constructor → build; no initState/dispose. StatefulWidget: createState → initState (once) → didChangeDependencies → build (many times); didUpdateWidget when the parent updates; dispose when removed. This is a comparison diagram, not a mandatory complete chain on every build.

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=10)

```text
CSE431 Mobile Programming · Module 4
```

## PDF page 11

Visual transcription (original PDF image inspected): resumed (visible, receiving input) → inactive (transitioning; input not delivered) → hidden (not visible, still running) → paused (in the background, not executing). Illustrations emphasize loss of input and visibility. Read with PDF pp.4–9 for the five-state enum, detached, and observed scenarios; the drawing is simplified.

[Open original page](../../lecs/5-appLifecycle%20%281%29.pdf#page=11)

```text
CSE431 Mobile Programming · Module 4
```
