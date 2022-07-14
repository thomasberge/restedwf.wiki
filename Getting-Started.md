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