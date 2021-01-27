# Initialize wicket-iziToast

In your application initialize process (org.apache.wicket.Application#init())

## Ex. Use the IziToastBehavior to convert all feedback messages to toast.

```java
IziToastSetting.createInitializer(this)
	.setAutoAppendBehavior(true)
	.initialize();
```


## Ex. Use the IziToastBehavior to convert only info feedback messages to toast.

```java
IziToastSetting.createInitializer(this)
	.setAutoAppendBehavior(true)
	.setMessageFilter(feedbackMessage -> feedbackMessage.getLevel() == FeedbackMessage.INFO)
	.initialize();
```

## Ex. Use the IziToastBehavior to add only iziToast resources(.js .css) to page.
The all feedback messages are not converted.
Only add iziToast resources to page.
```java
IziToastSetting.createInitializer(this)
	.setAutoAppendBehavior(true)
	.setMessageFilter(feedbackMessage -> false)
	.initialize();
```