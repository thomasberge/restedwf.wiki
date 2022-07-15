Getting started is fairly easy, especially if you have some knowledge of Dart and installing packages. RestedWF is designed to be as low entry as possible. It is also recommended to run your server environment through containers, at least for the development phase - though it is by no means a requirement. The reason it is recommended is to promote the practice of smaller, dedicated services cooperating to form a web app. If you prefer the monolithic approach of having most of your logic in one place then that works as well.


#### Installation

Rested Web Framework is not yet available as a dart package. Instead you have to link to this repo as a requirement in the `pubspec.yaml` file. Add `ref: dev` on the same level as `url` if you wish to use the development branch.

If you leave out `ref: dev` then you will get the main, stable(ish) release.

```yaml
  restedwf:
    git:
      url: https://github.com/thomasberge/restedwf
```

Import the package to get access to all of its objects. There should be no need to reference other files internal to RestedWF.

```dart
import 'package:restedwf/rested.dart';
```

If you plan to use RestedWF to create web pages then installing RestedScript is also recommended. See more [here](https://github.com/thomasberge/rested_script).


#### Running a server

RestedWF utilizes the standard dart HTTP handler in a single thread. Work are being done to build a standard multi-threaded server. You can of course build your own, but please be aware that things like sessions would only exist on the thread it was created unless you write code to tackle that.