# Usage

After you install it, here's how to use Flutter. The package includes three different versions.

## FrostColor

The version with hex codes verifies the color.

```dart
import 'package:frostcolor/frostcolor.dart';

final frostcolor = FrostColor();


final colorexample = frostcolor.frostColor( hex: '#000000');


final stringexample = frostcolor.frostSTRColor( hex: '#000000');
```

## Fast FrostColor

Hex code checks are not provided. There are no controls for fast operation.

```dart
import 'package:frostcolor/frostcolor.dart';

final frostcolor = FrostColor();

final colorexample = frostcolor.ffColor( hex: '#000000')

```

## Direct FrostColor

It lets you convert directly by making a call without using a function.

```dart
import 'package:frostcolor/frostcolor.dart';

final colorexample = DFColor( hex: '#000000');

```

## Extension

Build Context makes it easy for you to get things done.

### FrostColor

```dart
import 'package:frostcolor/frostcolor.dart';

final stringexample = context.frostSTRColor( hex: '#000000');

final colorexample = context.frostColor( hex: '#000000');

```

### Fast FrostColor

```dart
import 'package:frostcolor/frostcolor.dart';

final fastexample = context.ffColor( hex: '#000000')

```
