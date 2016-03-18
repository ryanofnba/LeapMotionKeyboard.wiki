# Implementation
This project is building on top the of [LeapMotion SDK](https://developer.leapmotion.com) in Java. This application is built using the MVC framework where modules are separated in to Models, Views and Controller. The main Model in this project is the AppState class. The main Controller is MainListener. The View is the GUI.
## Classes
### AppState.java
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
### MainListener.java
    * Listens to inputs from the SDK
    * Updates the state
    * Determine whether the cursor is on a certain key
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
### CircleLayout.java
    * Layout Manager for the keys to be displayed on the GUI
    * Used by the GUI
```java
class leap_keyboard.CircleLayout implements java.awt.LayoutManager {
  java.util.ArrayList components;
  java.util.ArrayList names;
  public leap_keyboard.CircleLayout();
  public leap_keyboard.CircleLayout(boolean);
  public void addLayoutComponent(java.lang.String, java.awt.Component);
  public void layoutContainer(java.awt.Container);
  public java.awt.Dimension preferredLayoutSize(java.awt.Container);
  public java.awt.Dimension minimumLayoutSize(java.awt.Container);
  public void removeLayoutComponent(java.awt.Component);
  public java.lang.String toString();
}
```
### GUI.java
    * Draws the display
    * Gets updated by the model via Observer-Observerable pattern
    * Draws the cursor on the screen
```java
public class leap_keyboard.GUI implements java.util.Observer {
  public static final int kWidth;
  public static final int kHeight;
  public static final int kCharPanelHeight;
  public leap_keyboard.GUI(leap_keyboard.AppState);
  public static void main(java.lang.String[]);
  public void update(java.util.Observable, java.lang.Object);
  public java.util.List<java.awt.Point> getKeyPositions();
  public char getKey(int);
}
```
### Key.java
    * Represents a single key or character displayed on the GUI
```java
public class leap_keyboard.Key extends javax.swing.JPanel {
  public leap_keyboard.Key(java.lang.String);
  public java.lang.String toString();
}
```
### KeyBoardPanel.java
    * Represents the panel that holds the keyboard
```java
class leap_keyboard.KeyBoardPanel extends javax.swing.JComponent {
  int xPos;
  int yPos;
  public leap_keyboard.KeyBoardPanel();
  public void paintComponent(java.awt.Graphics);
}
```
### Main.java
    * Main program
    * redirects input to the Controller(MainListener.java)
```java
public class leap_keyboard.Main {
  public leap_keyboard.Main();
  public static void main(java.lang.String[]) throws javax.sound.midi.MidiUnavailableException;
}
```

## Obstacles
Initially we decided to develop our application using Unity but that turned out to be a huge waste of time. Unity turned out to be quite challenging to grasp and have a steep learning curve. We reevaluated and decided to use a more familiar platform - Java. 