# Features
The main problem that we want to solve with our keyboard software is to allow users of small screen devices to type accurately and efficiently. To solve that problem, we came up with this set of features that we want to implement:
   * Swipe to type - Check
   * Type using Leap Motion's sensor - Check
   * Autocorrect
   * Auto complete
   * 3D Depth detection for switching keyboard layouts

We managed to successfully implement the 2 core features, swipe to type and to type using Leap Motion's sensors.

# Performance
Performance wise, we wanted our software to provide a smooth and accurate experience to our users. However, based on our observation and data analysis from our experiments with our testers, the performance turned out to be way below our expectation. Although we are only targeting lightweight users (users who won't be using the keyboard to type full paragraphs), our experiments shows that light tasks such as typing a short sentence took much more effort to type than on a traditional on-screen keyboard. It took our uses an less than optimal 3:42 to type a simple sentence. Accuracy was also a problem as there were an average of 16% error rate despite the slow typing time.

# Interesting technical and implementation issues
* We initially started implementation by using Unity but the learning curve was really steep. Our initial attempt was unsuccessful.
* After trying to develop on Unity, we switched to develop in Java.
* Developing in Java was successful and was easy.
* One interesting problem we ran into was a threading issue. Initially we developed our app on a single thread. As the application's size grew, the time it took to run the app was longer than the time it took for leap motion to update each frame. We then switched most of our logic over on to a different thread keeping only setting the AppState on the same thread as the main application.

# Lessons learned
   * We initially thought Leap Motion's sensor technology was more advanced. As we started developing and testing with it, it performed much slower and inaccurate as we thought and it made our product's performance less than optimal.
   * Even though typing in space using finger motion is new to all of our testers, it didn't take them long to get the hang of it and based on our repetition test, all of our testers showed a considerable improvement within minutes of using the keyboard.
   * Our users didn't like the experience of the keyboard mainly due to the performance issue, but they all seemed to liked the idea of being able to type with the keyboard. This shows that our idea would work if we can solve the performance issue.
 
# Future work
   * Possible follow up when there are new wearable devices such as smartwatches comes equipped with Leap Motion's technology or something similar built in. As of now, we don't see much improvement can be made using the current motion detection technology.
