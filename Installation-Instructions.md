# GUIDE: Installing MenuMaker
Follow the instructions below to utilize MM in your app.
## 1. Insert gradle dependency into module build.gradle file
```gradle
compile 'com.github.holtzapfel:MenuMaker:cb6fb6a'
```
## 2. Create new activity that extends **MMActivity**
```java
public class MainActivity extends MMActivity{
...
}
```
That's it!  Now, get started by [Creating a Basic Menu](https://github.com/holtzapfel/MenuMaker/wiki/Creating-a-Basic-Menu).