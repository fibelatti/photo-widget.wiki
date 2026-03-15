Welcome to the Material Photo Widget Wiki. This space contains useful information about the app.

# Unsupported Features

This page documents features that were considered and explored but ultimately decided against. It
provides context for anyone wondering why a particular idea isn't in the app, whether that's for
technical, policy, or scope reasons.

## App Behavior

### Keep-alive service

The app itself is not used frequently, only when you need to edit a widget. Widgets run
independently within your app launcher. This can make Android think that the app is not important,
and the system will stop it to claim back resources. When the app is stopped, its widgets are too.

What's known in Android as a _Foreground Service_ could remediate this issue as it would allow the
app to run continuously, keeping widgets up-to-date and informing the system that the app is
important. Unfortunately, Android is becoming increasingly strict with apps that require this type
of service, requiring developers to go through a special review on Play Console, increasing the risk
of app rejections.

You can find useful resources in the app settings tab to ensure that the widget works as expected.

## Photo Formats & Sources

### Animated GIFs

While commonly requested, the way Android widgets work makes this very challenging to support while
maintaining good app performance as well as not increasing the battery consumption.

Officially, widgets can only display static images. Animated GIFs are nothing more than a bunch of
static images (frames) played on a loop. It's possible for the app to mimic this behavior for
simpler GIFs, but this means that the app needs to constantly run. Given these constraints, adding
GIF support is not planned.

### Videos

While commonly requested, this is fundamentally constrained by how Android widgets work. There's a
limited set of allowed UI components and no support for videos.

### Google Drive integration

While using Google Drive as a source for widget photos would be useful, there's no suitable library
or API to integrate with it. This means that there's no official way for the app to:

- Authenticate with Google Drive in a safe way, with user privacy in mind (such as OAuth)
- Retrieve photos in a widget-friendly way

There are also no plans to add support for other proprietary cloud storage services (OneDrive,
Dropbox, etc.). Without a common protocol, each addition would significantly increase the app's
complexity.

### Sync with wallpaper

As of Android 13, it's no longer possible for apps to access the current wallpaper. See:

- https://github.com/fibelatti/photo-widget/issues/345
- https://issuetracker.google.com/issues/237124750#comment53
- https://issuetracker.google.com/issues/237124750#comment60

## Widget Behavior

### Tap action: Folder shortcuts

Widgets can already be customized to be used as shortcuts for opening Apps or URLs. While opening a
folder on your device would be useful, there's no Android API that allows users to select a
directory for this purpose, nor an API to open such directory on demand.
