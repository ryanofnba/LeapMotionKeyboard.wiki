# Implementation
This project is building on top the of [LeapMotion SDK](https://developer.leapmotion.com) in Java. This application is built using the MVC framework where modules are separated in to Models, Views and Controller. The main Model in this project is the AppState class. The main Controller is MainListener. The View is the GUI.
## Classes
* AppState.java
    * Contains:
        * finger positions
        * current key
        * current word
        * current sentence 
```java
    public class leap_keyboard.AppState extends java.util.Observable {
      public leap_keyboard.AppState();
      public int getFingerX();
      public int getFingerY();
      public int getFingerZ();
      public void setFingerX(int);
      public void setFingerY(int);
      public void setFingerZ(int);
      public char getCurKey();
      public java.lang.String getCurWord();
      public java.lang.String getCurSentence();
      public void updatedCurrentCharacter(char);
    }
```
* MainListener.java
    * Listens to inputs from the SDK
    * Updates the state
```java
class leap_keyboard.MainListener extends com.leapmotion.leap.Listener {
  leap_keyboard.MainListener();
  public void onInit(com.leapmotion.leap.Controller);
  public void onConnect(com.leapmotion.leap.Controller);
  public void onFrame(com.leapmotion.leap.Controller);
  public void onDisconnect(com.leapmotion.leap.Controller);
  public void onExit(com.leapmotion.leap.Controller);
  public long map(long, long, long, long, long);
  public void setKeys(java.awt.Point[]);
  public java.lang.Character matchKeyPos();
  public boolean withinRange(java.awt.Point, java.awt.Point, int);
  static leap_keyboard.AppState access$0(leap_keyboard.MainListener);
}
```