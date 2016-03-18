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
    * 