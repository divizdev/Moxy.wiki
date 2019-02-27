## Getting Moxy

Firstly, add base Moxy module and compiler module in dependencies:
```groovy
dependencies {
  ...
  compile 'com.arello-mobile:moxy:latest'
  annotationProcessor 'com.arello-mobile:moxy-compiler:latest'
}
```

Base Moxy module will be provide all the usual components, such as `MvpPresenter`, `MvpView`, `MvpDelegate` and so on.

Compiler will be generate code:
- for `MvpPresenter` creation and injection
- of `ViewState`
- for injection `ViewState` to `Presenter`

These modules enough to remove boilerplate code.

Secondly, for additional base view classes `MvpActivity` and `MvpFragment` add this:
```groovy
dependencies {
  ...
  compile 'com.arello-mobile:moxy-android:1.4.5'
}
```
If you planing to use AppCompat, then you can use `MvpAppCompatActivity` and `MvpAppCompatFragment`. For this add `moxy-app-compat` module instead of `moxy-android`:
```groovy
dependencies {
  ...
  compile 'com.arello-mobile:moxy-app-compat:1.4.5'
}
```

## Hello world
The simplest use of Moxy is as follows:

### Create _View_ interface
```java
public interface HelloWorldView extends MvpView {
	void showMessage(int message);
}
```
This allow _Presenter_ to know, what _View_ can do.

### Create _Presenter_
```java
@InjectViewState
public class HelloWorldPresenter extends MvpPresenter<HelloWorldView> {
	public HelloWorldPresenter() {
		getViewState().showMessage(R.string.hello_world);
	}
}
```
Here we determine that `Presenter` will be work with`HelloWorldView`. And that _Presenter_ sends _Command_ `showMessage` ASAP. Also, `@InjectViewState` will **generate** _ViewState_-class for `HelloWorldView`, will **create** new instance of this _ViewState_ and will **inject** this instance to _Presenter_. And then you can don't worry about nullability of `getViewState()` – it's always not-null.

### Implementation of _View_
```java
public class HelloWorldActivity extends MvpAppCompatActivity implements HelloWorldView {

	@InjectPresenter
	HelloWorldPresenter mHelloWorldPresenter;

	private TextView mHelloWorldTextView;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_hello_world);

		mHelloWorldTextView = ((TextView) findViewById(R.id.activity_hello_world_text_view_message));
	}

	@Override
	public void showMessage(int message) {
		mHelloWorldTextView.setText(message);
	}
}
```
This `HelloWorldActivity` extends `MvpAppCompatActivity`. This allow to much simply inject _Presenter_ to this `Activity`. Also, this removes from us liable for processing lifecycle callbacks. Next we inject `HelloWorldPresenter` to this `Activity`. We should not worry about instance of this _Presenter_. Regardless of _Activity_ will be restarted, here will be injected same instance of HelloWorldPresenter.

## Run
Thats all! Next you should build and run project. You shouldn't worry about communications between MVP-components. Moxy do it. Moxy generate boilerplate code. Moxy will take care of lifecycle Android components. You should write only logic and UI. No more =)